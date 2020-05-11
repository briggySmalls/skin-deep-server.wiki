# Installation

I'm afraid these instructions will assume you are on macOS. Make sure you have [homebrew](https://brew.sh/) installed.

## Git

No surprises here:

```bash
# Install git
brew install git
```

## Trellis

Ultimately you'll need to install all the bits that [Trellis](https://roots.io/docs/getting-started/macos/#requirements) asks you to.

```bash
# Install virtualbox
brew cask install virtualbox

# Install vagrant
brew cask install vagrant

# Install trellis CLI
brew install roots/tap/trellis-cli
```

## Composer

Bedrock uses composer to manage wordpress dependencies:

```bash
brew install composer
```

## Yarn

Sage uses yarn to manage frontend dependencies

```bash
brew install yarn
```

## Ansible

Ansible is used to interact with staging/production deployments, including fetching the database for local development.

Trellis uses an outdated version of ansible, so you'll have to install a specific version:

```bash
pip install ansible==2.8.4
```

## Clone

Checkout the source:

```bash
git clone https://github.com/briggySmalls/skin-deep-server.git
```

## Add secrets

This project makes uses of the [vault](https://roots.io/docs/trellis/master/vault/) feature provided by ansible to encrypt sensitive information, allowing us to save it in the repository. For example, [wordpress salt keys](https://www.wpexplorer.com/wordpress-salts-security-keys/) and user account details.

Before you can start the local development server you will need to creat the super-secret `trellis/.vault-pass` file, which contains the super-secret passphrase used to encrypt these files. You'll need to ask [@briggySmalls](https://github.com/briggySmalls) nicely.
