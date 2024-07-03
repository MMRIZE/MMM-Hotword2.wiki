# MMM-Hotword2
MagicMirror module with Picovoice's Porcupine for Hotword detector. 

My previous `MMM-Hotword` module is deprecated due to `snowboy` hot-word detecting engine closing its service. Fortunately, PICOVOICE's Porcupine and its siblings are good enough and cheap. So I rebuilt the hot-word detector again.


## [[1. Installation]]

## [[2. Configuration]]

## [[3. Control]]

## [[4. How to Use]]

## [[5. Real Usage Examples]]

## Misc.

### History
#### `1.0.0` (2024-07-03)
- Released

### Author
- Seongnoh Yi / eouia0819@gmail.com











## Real Usage Examples;
### Show and Hide modules by calling "COMPUTER"
```js
{
  module: "MMM-Hotword2",
  position: "bottom_right",
  config: {
    hotwords: [
      {
        hotword: "COMPUTER",
        restart: true,
        onDetect: ({ helper, error }) => {
          const toShow = [ "clock", "weather"]
          const toHide = [ "calendar", "newsfeed"]
          const modules = helper.getModules()
          for (const module of modules) {
            if (toShow.includes(module.name)) module.show()
            if (toHide.includes(module.name)) module.hide()
          }
        },
      },
    ],
  },
},
```
