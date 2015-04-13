include the markers directive inside the map directive:
```html
<map zoom="map.zoom" center="map.center">
    <markers locations="markers.locations" icon="markers.icon"></marker>
</map>
```

```js
$scope.markers = {
  locations: [
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      icon: {
        type: 'html',
        template: '<div>Your icon</div>',
        window: {
          template: '<div>This is the window template</div>'
        }
      }
    },
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      icon: {
        type: 'html',
        template: '<div>Your icon</div>'
      }
    }
  ],
  icon: {
    type: 'html',
    template: '<div ng-bind="content"></div>',
    window: {
      template: '<div>this is the window template</div>'
    }
  }
};
```