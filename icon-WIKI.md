The `icon` option allows you to convert raw svg icons to Grommet icons. Grommet icons are based on ReactJS and have a lot of accessibility goodies.

### Example

```javascript
var opts = {
  icons: {
    source: 'src/img/icons', //location for the raw icons
    destination: 'src/js/components/icons/base', //where the converted Grommet icons should go
  }
};
```