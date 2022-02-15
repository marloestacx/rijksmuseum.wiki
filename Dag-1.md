Data ophalen api

```js
function getData() {
  fetch("https://www.rijksmuseum.nl/api/nl/collection?key=c5r1klvi&ps=100")
    // JSON data
    .then((response) => {
        return response.json();
    })
    .then((response) => {
      console.log(response.artObjects);
    })
    .catch(function (err) {
      // Catch error
      console.log(err);
    });
}

getData();

```
