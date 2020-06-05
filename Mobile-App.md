# Expo CLI

[Problemas comunes en expo](https://github.com/Rocketseat/expo-common-issues)

```bash
# instalar CLI
$ yarn global add expo-cli

#Comprobar si expo esta instalado
$ expo --version
# si no reconoce el comando expo y estamos usando zsh agregemos el path de yarn al archivo .zshrc 
export PATH=$HOME/.yarn/bin:$PATH

# Crear un nuevo proyecto
$ expo init <nameProyect>
# te permite seleccionar un template en este caso usaremos black typescript
```

## Google fonts

[Expo con google fonts](https://github.com/expo/google-fonts)

```bash
$ expo install expo-font @expo-google-fonts/ubuntu @expo-google-fonts/roboto
```

## React navigation

[react navigation](https://reactnavigation.org/docs/getting-started)
[react navigation stack](https://reactnavigation.org/docs/stack-navigator/)

```bash
$ yarn add @react-navigation/native
$ expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view
$ yarn add react-native-reanimated react-native-gesture-handler react-native-screens react-native-safe-area-context @react-native-community/masked-view

#realizar navegacion mediante botones para regresar a una pagina anterior
$ yarn add @react-navigation/stack
```