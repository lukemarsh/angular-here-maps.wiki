include the markers directive inside the map directive:
```html
<map zoom="map.zoom" center="map.center">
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

By default, the marker directive will use the Here Maps default icon.

If you set a template, you can use your own html.

This can be done in two ways;

1. Create the same template for every marker icon:
```html
<markers locations="markers.locations" icon="markers.icon></marker>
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
  ],
  icon: {
    template: '<div>Your icon</div>'
  }
};
```

2. Create a different template for each marker icon:
```js
$scope.markers = {
  locations: [
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      icon: {
        template: '<div>Your new icon</div>'
      }
    },
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      icon: {
        template: '<div>Another icon</div>'
      }
    }
  ]
};
```

## External Icon Templates

To use an html file as your template, you can use templateUrl:

```js
icon: {
  templateUrl: 'path_to_template.html'
}
```

## Unique identifiers for markers

You can supply an ID for each marker to differentiate between them.

```js
$scope.markers = {
  locations: [
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      id: 1
    },
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      id: 2
    }
  ]
};
```

To access this ID in your icon template, you can use "{{ id }}"

## Events

### Tap

To execute custom code when a user taps the marker icon, you can use the tap event.

```js
icon: {
  events: {
    tap: function(data) {
      // ADD CUSTOM CODE HERE
    }
  } 
}
```

N.B. Marker templates have access to $scope and ID