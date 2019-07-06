Buttons are, well, used to receive user tap events.

## Properties

In Equinox, you can create a button using `EqButton` widget. It has a few properties:
- `VoidCallback onTap` (required) - called when user taps the button. The button is disabled if `null` is provided.
- `String label` - if provided, will display text in the button.
- `IconData icon` - if provided, will display icon in the button.
- `Positioning iconPosition` - controls the position of the icon.
- `WidgetStatus status` - status of a button. Colors the button accordingly.
- `WidgetShape shape` - shape of a button. Controls the borderRadius parameter.
- `WidgetSize size` - size of a button. Pretty self-explanatory.
- `WidgetAppearance appearance` - the appearance of a button. More below.

## Basic button

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/jlocR9E.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(onTap: () {}, label: 'Active'),
  EqButton(onTap: null, label: 'Disabled'),
]
</pre>
</tr>
</table>

## Button colors

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/zcSM5XE.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(
    onTap: () {},
    label: 'Success',
    status: WidgetStatus.success,
  ),
  ...
]
</pre>
</tr>
</table>

## Button sizes

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/U1o080X.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(
    onTap: () {},
    label: 'Giant',
    size: WidgetSize.giant,
  ),
  ...
]
</pre>
</tr>
</table>

## Button shapes

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/GxhWd2A.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(
    onTap: () {},
    label: 'Round',
    shape: WidgetShape.round,
  ),
  ...
]
</pre>
</tr>
</table>

## Button with icon

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/4BgXfWp.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(
    onTap: () {},
    label: 'Left',
    icon: EvaIcons.star,
    iconPosition: Positioning.left,
  ),
  ...
]
</pre>
</tr>
</table>

## Outline appearance

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/ejclEjk.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(
    onTap: () {},
    label: 'Outline',
    appearance: WidgetAppearance.outline,
  ),
  ...
]
</pre>
</tr>
</table>

## Ghost appearance

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/MhNsUk5.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqButton(
    onTap: () {},
    label: 'Outline',
    appearance: WidgetAppearance.ghost,
  ),
  ...
]
</pre>
</tr>
</table>
