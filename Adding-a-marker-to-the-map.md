include the marker directive inside the map directive:
```html
<map zoom="map.zoom" center="map.center">
    <marker coordinates="marker.coordinates"></marker>
</map>
```

```js
$scope.marker = {
  coordinates: {
    lng: -0.135559,
    lat: 51.513872
  }
}
```

By default, the marker directive will use the Here Maps default icon.

If you set a template, you can use your own html.

```html
<marker coordinates="marker.coordinates" icon="marker.icon"></marker>
```

```js
$scope.marker = {
  coordinates: {
    lng: -0.135559,
    lat: 51.513872
  },
  icon: {
    template: '<div>Your icon</div>'
  }
};
```

## External Icon Templates

To use an html file as your template, you can use templateUrl:

```js
icon: {
  templateUrl: 'path_to_template.html'
}
```