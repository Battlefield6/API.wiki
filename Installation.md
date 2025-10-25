The installation process is fairly simple and is handled by the package manager `npm`:

```
npm install --save battlefield6-api
```

After installation, you can directly switch to [Usage](Usage)!

## Development
If you would like to contribute to this project, additional software must be installed:

### Protobuf
```
WinGet install Google.Protobuf
```

### Initial Project setup
First, clone this repository:
```
git clone https://github.com/Battlefield6/API.git
```
after an initial fetch, you need to install all depencies:
```
cd ./API/

npm install
```

We using [`IntelliJ IDEA (Ultimate)`](https://www.jetbrains.com/idea) for development, because the tool sets for unit tests and general development are much more user-friendly than in `Visual Studio Code`.

However, you can also use `VSCode` or any other editor or IDE as long as the code base remains the same.