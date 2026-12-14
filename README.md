# 🥏 UltimateApp - Disc In

Developing an app to enhance Ultimate coaching abilities

## ⌨️ Development

You need a recent version of nodejs.

Clone the project and install all its dependancies:

```
git clone git@github.com:greenearth266/UltimateApp.git
cd UltimateApp
yarn install
```

Copy the environment file and fill the blanks:

```
$ cp .env.example .env
```

(Firebase env variables are only used if you share custom plays or drills)

And finally, start the project:

```
yarn start
```

### External dependencies

The Disc In app relies on **Firebase** for sharing drills and plays. For this reason, each play gets a unique "**share identier**" whoch is a 10 characters long hexadecimal string. It makes sure plays and drills uploaded on Firebase do not override one another. It is different from the **id/uuid** plays and drills have locally, used to manage the redux store and make sure each action is applied to the right record. This is necessary because users may download the same drill several times, or reshare a drill they have downloaded, without impacting other instances of the drill.
