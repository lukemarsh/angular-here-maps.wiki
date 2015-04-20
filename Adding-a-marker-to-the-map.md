include the marker directive inside the map directive:
```html
<map zoom="map.zoom" center="map.center">
    <marker coordinates="marker.coordinates" icon="marker.icon"></marker>
</map>
```

By default, marker directive will set your icon to the default here-map icon.
If you set the type of the icon to html, you can set your own template:
```js
$scope.marker = {
  coordinates: {
    lng: -0.135559,
    lat: 51.513872
  },
  icon: {
    type: 'html',
    template: '<div>Your icon</div>'
  }
};
```

## External Icon Templates

To use an html file as your template, you can use templateUrl:

```js
icon: {
  type: 'html'
  templateUrl: 'path_to_template.html'
}
```