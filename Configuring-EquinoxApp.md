So, in order to use this package, you have to use `EquinoxApp`. It is a widget that combines features from `MaterialApp` and provides required themes and settings for Equinox.

How do I use it?

Well, simply put, you just replace `MaterialApp` or `CupertinoApp` with `EquinoxApp`, and pass a theme into it.

So, if it was like this:

```dart
return MaterialApp(
  theme: ThemeData(
    primaryColor: Colors.blue,
  ),
  title: 'Flutter Demo',
  home: HomePage(),
);
```

Now it should be like this:

```dart
return EquinoxApp(
  theme: EqThemes.defaultDarkTheme, //Or EqThemes.defaultLightTheme
  title: 'Flutter Demo',
  home: HomePage(),
);
```

Notice that `theme` parameter has changed. Equinox uses its own theming system, so you will have to change that too.

Well, that's almost it. You can use all of your widgets straight away, but still there is one more thing. Remember `Scaffold`? Well, Equinox uses its own widget called `EqLayout`. It provides some features such as `appBar`, `theme`, etc.

```dart
return EqLayout(
  appBar: EqAppBar(
  centerTitle: true,
  title: 'Auth test',
  subtitle: 'v0.0.3',
  bottom: EqTabs(
    //Configure tabs 
  ),
  child: // Your body
);
```

Now you can use `Equinox` to its full power :)