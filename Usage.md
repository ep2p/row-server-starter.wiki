# Usage

## Configuration through properties

By adding the springboot row starter dependency, row will be configured to run when your project starts.
First of all, in case you want to add the dependency, and not start row, for example in test environments, you can change these configurations in your application.properties:

```
row.enable = false;
row.ws.enable = false;
```
By disabling row, websocket is disabled too. But in case you want to make change in default handlers, you better disable ws too so you can override it with your own websocket handlers. By setting `row.ws.enable = false` row will not create websocket endpoints for your application, but still scans your packages and creates protocol wrapper.



## Annotations

Most of row usage happens through annotations that are provided by spring itself, but you need to know about couple of them that is specific for row.

**@RowController**: This annotation is used to create a row controller. Its already extending springs **RestController**, so you might consider changing your `RestControllers` to `RowControllers` only on the controllers that you want to be scanned by row.

**@RowIgnore**: In case there are some contoller methods that you want to be skip during controller scanning, you should annotate them with `RowIgnore`. This means your application wont serve those endpoints.