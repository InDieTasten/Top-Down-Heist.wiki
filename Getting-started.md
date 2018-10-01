# How to setup a development environment

Currently, the development environment is tested only on a Windows machine. Similar steps should make the app run just as fine on MacOS or Linux though.

## Prerequisites

- Visual Studio 2017.7.2 or later
- .NET Core SDK 2.1.300 or later
- NodeJS v8.11.2 or later

## Installing

1. Get the repository

`git clone https://github.com/InDieTasten/Top-Down-Heist.git`

2. Enter folders

`cd Top-Down-Heist/TopDownHeist`

3. Install node modules

`npm i`

## Running

To run the application, open the TopDownHeist.sln solution file with VisualStudio, select "TopDownHeist" as startup project and hit Run (F5 by default).

**Note:** Make sure to run `npm run build` to build the game.bundle.js. When developing on the game client, I recommend using `npm run watch`.