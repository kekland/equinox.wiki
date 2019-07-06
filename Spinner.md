A spinner shows user that something is updating or loading.

## Parameters
`WidgetStatus status` - controls the color of the spinner.
`WidgetSize size` - controls the size.


## Basic spinner

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/5eoUycg.jpg" /></td>
<td width="50%">
<pre lang="dart">
return EqSpinner();
</pre>
</tr>
</table>

## Spinner colors

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/PWdFH8Y.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqSpinner(
    status: WidgetStatus.success,
  ),
  ...
]
</pre>
</tr>
</table>

## Spinner sizes

<table>
<tr>
<td width="50%"><img src="https://i.imgur.com/TWYNUrY.jpg" /></td>
<td width="50%">
<pre lang="dart">
[
  EqSpinner(
    size: WidgetSize.giant,
  ),
  ...
]
</pre>
</tr>
</table>
