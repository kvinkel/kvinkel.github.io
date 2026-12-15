# Portfolio

A portfolio website created using HTML, CSS, and JavaScript to showcase some personal projects and more. The website uses a CSS grid layout and consumes the [Raspberry Environment aPi](https://github.com/kvinkel/raspberry-environment-api) to show sensor data.

## Development

The scripts are ES modules, which browsers won't load from `file://`, so serve the site over HTTP when testing changes. On Linux, from the repository root:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser and reload after each change. Stop the server with `Ctrl+C`.
