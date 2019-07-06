Cards are typically used to display a block of information.

## Properties

In Equinox, you can create cards by using `EqCard`.
- `Widget child` (required) - contents of the card.
- `Widget header` - widget to put before the content. None will be drawn if `null` is provided.
- `Widget footer` - widget to put after the content. None will be drawn if `null` is provided.
- `WidgetStatus status` - status of the card. Controls the coloring.
- `CardStatusAppearance statusAppearance` - controls how status is displayed.
- `WidgetShape shape` - controls the border radius.
- `EdgeInsets padding` - controls the padding of the `child`. Defaults to `16px`.
- `EdgeInsets headerPadding` - controls the padding of the header. If none provided will default to `padding`.
- `EdgeInsets footerPadding` - controls the padding of the footer If none provided will default to `padding`.

## Basic card

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/EeGHal0.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  header: Text('Basic card'),
  child: Text(equinoxDescription),
);
</pre>
</tr>
</table>

## Card with header and footer

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/J2DIFXp.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  header: Text('With header and footer'),
  child: Text(equinoxDescription),
  footer: Text('By Wikipedia'),
);
</pre>
</tr>
</table>

## Card with status

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/h0RzmFr.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  status: WidgetStatus.success,
  statusAppearance: CardStatusAppearance.header,
  header: Text('With status'),
  child: Text(equinoxDescription),
  footer: Text('By Wikipedia'),
);
</pre>
</tr>
</table>

## Card with status as a tiny strip

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/QRzh7MP.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  status: WidgetStatus.warning,
  statusAppearance: CardStatusAppearance.strip,
  header: Text('With status as a tiny strip'),
  child: Text(equinoxDescription),
  footer: Text('By Wikipedia'),
);
</pre>
</tr>
</table>

## Fully colored card

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/5pYPFUd.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  status: WidgetStatus.danger,
  statusAppearance: CardStatusAppearance.body,
  header: Text('Full colored'),
  child: Text(equinoxDescription),
);
</pre>
</tr>
</table>

## Rectangle shape 

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/PqXlTqb.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  status: WidgetStatus.success,
  statusAppearance: CardStatusAppearance.strip,
  header: Text('Rectangle'),
  child: Text(equinoxDescription),
  shape: WidgetShape.rectangle,
  footer: Text('By Wikipedia'),
),
</pre>
</tr>
</table>

## Semi-round shape 

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/M42tPMx.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqCard(
  status: WidgetStatus.danger,
  shape: WidgetShape.semiRound,
  statusAppearance: CardStatusAppearance.strip,
  header: Text('Semi Round'),
  child: Text(equinoxDescription),
  footer: Text('By Wikipedia'),
),
</pre>
</tr>
</table>

