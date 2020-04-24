This page assumes you've followed the instructions in Installation.

## Install wordpress

## Configure dotenv

The wordpress installation includes ACF PRO which requires a licence key to install. You'll need to create a copy of `.env.example` saved as `.env`.

You will then need to provide a valid ACF PRO licence key under the variable `ACF_PRO_KEY`. Again, ask [briggySmalls](github.com/briggySmalls) nicely for this.

## Install 

```bash
cd ./site
composer install
```

# Start development server

Now build and run your local development server:

```bash
# Start
trellis up
```

You should now be able to navigate to `http://skindeepmag.test` and see...filth. The database has not been seeded and so there are likely to be all sorts of problems.

# Install theme

```bash
cd ./site/web/themes/sd-theme
composer install
yarn install
```
