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

By default, the markers directive will set the icon for each marker to the default here-map icon.
If you set the type of the icon to html, you can set your own template:

This can be done in two ways;

1. Create the same template for every marker icon:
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
    type: 'html',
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
        type: 'html',
        template: '<div>Your new icon</div>'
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

## External Icon Templates

To use an html file as your template, you can use templateUrl:

```js
icon: {
  type: 'html'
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