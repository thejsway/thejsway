# Query a web server

This chapter will teach you how to retrieve data from a web server through HTTP requests.

## Creating asynchronous HTTP requests in JavaScript

In the [previous chapter](chapter20.md), we discussed synchronous vs asynchronous requests. Since synchronous requests block the calling process until their result is received, only asynchronous HTTP requests should be used when building a web application. However, asynchronous code can be tricky to write and to understand, since statements won’t be executed in a linear and sequential fashion like with synchronous operations.

### The `fetch()` method

The standard way to send asynchronous HTTP requests in JavaScript is to use the `fetch()` method. Here is its general usage form.

```js
// Sends an asynchronous HTTP request to the target url
fetch(url)
  .then(response => {
    // Inspect the response here, including its HTTP status
  })
  .catch(() => {
    // Handle a rejected request or an error thrown in the previous handler
  });
```

!!! info

    You might encounter JavaScript code that uses an object called `XMLHttpRequest` to perform HTTP operations. This is a more ancient technique now replaced by `fetch()`.

### Under the hood: promises

When the `fetch()` method is executed, it immediately returns a **promise**, which is a wrapper for an operation whose result might be available in the future. A promise is in one of these states:

* *pending*: initial state, not fulfilled or rejected.
* *fulfilled*: meaning that the operation completed successfully.
* *rejected*: meaning that the operation failed.

A JavaScript promise is an object with `then()` and `catch()` methods. `then()` is called when the promise is **fulfilled**. It takes the operation result as a parameter. On the contrary, `catch()` is called when the promise is **rejected**.

What's great about promises is that they can be chained together. Here's how you could perform a series of asynchronous operations in JavaScript.

```js
getData()
  .then(a => filterData(a)) // Called asynchronously when getData() returns
  .then(b => processData(b)) // Called asynchronously when filterData() returns
  .then(c => displayData(c)) // Called asynchronously when processData() returns
  // ...
```

### Example: retrieving a text file

Let's start with a very basic example: displaying the content of a text file located on a web server. The file is [hosted on GitHub](https://raw.githubusercontent.com/bpesquet/thejsway/master/resources/languages.txt) and it has the following content.

```text
C++;Java;C#;PHP
```

Here's how to do this in JavaScript using `fetch()`.

```js
fetch(
  "https://raw.githubusercontent.com/bpesquet/thejsway/master/resources/languages.txt"
)
  .then(response => response.text()) // Access and return response's text content
  .then(text => {
    console.log(text); // Display file content in the console
  });

```

![Execution result](images/chapter21-01.png)

When `fetch()` receives a response, its promise fulfills with a `Response` object. The `text()` method reads the response body and returns another promise. The second `then()` handler displays the resulting string in the console.

!!! note

    To learn more about the `Response` object, consult, as usual, the [Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/API/Response).

### Dealing with errors

What happens if you mistype the file name? A server can send back a **404 Not Found** response. The browser still received a response, so the promise returned by `fetch()` fulfills. A network failure, on the other hand, causes the promise to reject.

Check `response.ok` before reading the body. It is `true` for HTTP status codes from 200 through 299. Throwing an error inside the `then()` handler rejects the promise it returns, so the same `catch()` handler can report both kinds of failure.

```js
fetch(
  "https://raw.githubusercontent.com/thejsway/thejsway/master/resources/languages.txt"
)
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    return response.text();
  })
  .then(text => console.log(text))
  .catch(err => {
    console.error(err.message);
  });
```

Run the example once, then change `languages.txt` to `missing-file.txt`. If the server returns a 404, the console displays `HTTP 404` instead of the contents of the error page.

## Handling JSON data

Let's advance to a more interesting and realistic scenario. Very often, data available on web servers are published under the JSON format.

### JSON and JavaScript

The JavaScript language offers native support for the JSON format:

* The `JSON.parse()` method transforms a JSON string into a JavaScript object.
* On the contrary, the `JSON.stringify()` method transforms a JavaScript object into a JSON string.

```js
// Define a JavaScript object
const plane = {
  manufacturer: "Airbus",
  model: "A320"
};
console.log(plane); // Display the object

const planeText = JSON.stringify(plane);
console.log(planeText); // Display the object as a JSON string

console.log(JSON.parse(planeText)); // Display the object
```

![Execution result](images/chapter21-03.png)

These methods can also handle JSON arrays.

```js
// Define an array containing two objects
const planes = [
  {
    manufacturer: "Airbus",
    model: "A320"
  },
  {
    manufacturer: "Boeing",
    model: "737"
  }
];
console.log(planes); // Display the array of objects

const planesText = JSON.stringify(planes);
console.log(planesText); // Display the array as a JSON string

console.log(JSON.parse(planesText)); // Display the array of objects
```

![Execution result](images/chapter21-04.png)

### Example: retrieving JSON content

 For example, the following JSON file `movies.json` contains information about some movies. This file defines an array containing three objects.

```json
[
  {
    "title": "The Wolf of Wall Street",
    "year": "2013",
    "author": "Martin Scorsese"
  },
  {
    "title": "Inside Out",
    "year": "2015",
    "author": "Pete Docter"
  },
  {
    "title": "Babysitting",
    "year": "2013",
    "author": "Philippe Lacheau and Nicolas Benamou"
  }
]
```

Here's how to retrieve this file from its URL and display each movie title in the console.

```js
fetch(
  "https://raw.githubusercontent.com/bpesquet/thejsway/master/resources/movies.json"
)
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    return response.json();
  })
  .then(movies => {
    // Iterate on the movie array
    movies.forEach(movie => {
      // Display title of each movie
      console.log(movie.title);
    });
  })
  .catch(err => {
    console.error(err.message);
  });
```

![Execution result](images/chapter21-05.png)

The `json()` method of the HTTP `Response` object returns a promise that resolves with the result of parsing the response text as JSON. As such, the `movies` parameter of the second `then()` is a plain JavaScript array that can be iterated upon.

## TL;DR

* HTTP requests sent to a web server need to be **asynchronous** to prevent blocking the client application while waiting for the server's response.

* `fetch()` returns a promise. A network failure rejects it. An HTTP error such as a 404 fulfills it with a `Response`, so check `response.ok` in the `then()` handler.

```js
// Sends an asynchronous HTTP request to the target url
fetch(url)
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    // Read the response body here
  })
  .catch(() => {
    // Handle a rejected request or an error thrown in the previous handler
  });
```

* The `fetch()` method demonstrates the use of **promises** to write asynchronous code in JavaScript. A promise is a wrapper for an operation whose result might be available in the future. It is either *pending* (initial state),  *fulfilled* (operation completed successfully) or *rejected* (operation failed).

* JavaScript deals with JSON content with the `JSON.parse()` (to transform a JSON text into an object) and `JSON.stringify()` method (to do the opposite).

* The `text()` and `json()` methods of a `Response` return promises. The first yields a string and the second parses JSON into a JavaScript value.

## Coding time!

### Language list

The objective of this exercise is to display the languages of the previous file [languages.txt](https://raw.githubusercontent.com/bpesquet/thejsway/master/resources/languages.txt) on a web page. Here is the starter HTML code.

```html
<h2>A few programming languages</h2>
<ul id="languageList">
</ul>
```

Write the JavaScript code that fetches the file from the web server and fills the HTML list.

![Expected result](images/chapter21-06.png)

### Famous paintings

In this exercise, you'll show information about some famous paintings on a web page table. JSON data is available [here](https://raw.githubusercontent.com/bpesquet/thejsway/master/resources/paintings.json).

 It has the following content.

```json
[
  {
    "name": "The Starry Night",
    "year": "1889",
    "artist": "Vincent Van Gogh"
  },
  {
    "name": "The Scream",
    "year": "1893",
    "artist": "Edvard Munch"
  },
  {
    "name": "Guernica",
    "year": "1937",
    "artist": "Pablo Picasso"
  }
]
```

Start from the following HTML code.

```html
<h2>Some famous paintings</h2>
<table id="paintings">
    <tr>
        <th>Name</th>
        <th>Year</th>
        <th>Artist</th>
    </tr>
</table>
```

Write the JavaScript code that fills a table with details about the paintings.

![Expected result](images/chapter21-07.png)
