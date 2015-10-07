include the marker directive inside the map directive:
```html
<map zoom="map.zoom" center="map.center" bounds="map.bounds">
    <markers locations="markers.locations"></marker>
</map>
```

```js
$scope.markers = {
  locations: [
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      }
    },
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      }
    }
  ]
};
```

To set bounds on the map, you need to pass two sets of co-ordinates:
[North West Latitude, North West Longitude, South East Latitude, South East Longitude]

You will have to calculate these values yourself as Here Maps doesn't provide the functionality

```js
$scope.map.bounds = [51.513872, -0.135559, 51.513872, -0.135559];
```