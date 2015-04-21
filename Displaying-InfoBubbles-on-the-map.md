Adding InfoBubbles when you click on markers can be done in two ways;

1. Use same window for each marker:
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
    template: '<div>Your icon</div>',
    window: {
      template: '<div>your window</div>'
    }
  }
};
```

2. Use a different window for each marker:
```js
$scope.markers = {
  locations: [
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      icon: {
        template: '<div>Your new icon</div>',
        window: {
          template: '<div>your window</div>'
        }
      }
    },
    {
      coordinates: {
        lng: -0.135559,
        lat: 51.513872
      },
      icon: {
        template: '<div>Another icon</div>',
        window: {
          template: '<div>Another window</div>'
        }
      }
    }
  ]
};
```

## External Window Templates

To use an html file as your template, you can use templateUrl:

```js
window: {
  templateUrl: 'path_to_template.html'
}
```

N.B. Window templates have access to $scope