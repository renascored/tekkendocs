# Welcome to TekkenDocs!

The app is deployed at [tekkendocs.com](https://tekkendocs.com). Tekken docs gathers frame data and learning resources for the video game Tekken.

## Development

The application is built with Remix, so follows their development standards. First run `npm install` to install all dependencies.

```sh
npm install
```

Start the Remix development asset server and the Express server by running:

```sh
npm run dev
```

Before making changes, read [CONTRIBUTING.md](CONTRIBUTING.md).

### Running without a Google API key

`npm run dev` reads the data from Google Sheets, which requires keys in the environment.
To run the app without these keys, use the frame data checked in to the repo:

```sh
npm run dev-local-data
```

This gives you the Tekken 8 frame data for all characters. Pages with other data, such as guides,
cheat sheets, anti strats, match videos and Tekken 7, still need the keys.

## License

this is for learning purposes right now, and i credit tekkendocs via sources with my personal fgdocs project.
