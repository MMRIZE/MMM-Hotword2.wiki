# MMM-Hotword2
MagicMirror module with Picovoice's Porcupine for Hotword detector. 

My previous `MMM-Hotword` module is deprecated due to `snowboy` hot-word detecting engine closing its service. Fortunately, PICOVOICE's Porcupine and its siblings are good enough and cheap. So I rebuilt the hot-word detector again.


## [[1. Installation]]

## [[2. Configuration]]

## [[3. Control]]

## [[4. How to Use]]

## [[4. Real Usage Examples]]

## Misc.

### History
#### `1.0.0` (2024-07-03)
- Released

### Author
- Seongnoh Yi / eouia0819@gmail.com










## HOW TO USE
### 1. Standalone Voice Commander
You can use `MMM-Hotword` as a standalone voice commander or for MagicMirror
```js
{
  module: "MMM-Hotword",
  position: "bottom_left",
  config: {
    startOnBoot: true,
    hotwords: [
      {
        hotword: 'DoSomething', // I assume you built this custom hotword.
        file: 'dosomething.ppn',
        continuousRecording: false, // You may not need continuous recording for this kind of short-word command.
        onDetect: async ({ helper }) => {
          console.log("'Do Something' hotword detected!")
          // helper.sendMessage("DO_SOMETHING")
          // helper.getModule("MMM-Something").doSomething()
          // helper.shellExec("dosomething.sh -option 1")
          // ... whaterver
        }
      },
    ...
```

### 2. Hotword detector & Voice interface for other modules
This module also be used as a Hotword detector & vocal interface of user-input for other modules, if they could handle it.
```js
{
  module: "MMM-Hotword",
  position: "bottom_left",
  config: {
    startOnBoot: false,
    // hotwords: [], // If 3rd party model could provide hotword definition, you may not need to define them here by yourself.
  },
}
```

```js
/* In MMM-Something module */
this.sendNotification('HOTWORD_ACTIVATE', {
  config: {
    hotwords: [
      {
        hotword: 'YES_I_CAN',
        file: 'yesican.ppn',
        onDetect: async ({ helper }) => {
          console.log("User said 'yes'")
        }
      }
    ]
  },
  callback: (response) => {
    if (response.error) console.log(response.error)
  }
})
```

### 3. User's voice recording.
And, this module could be used as a voice recorder for other modules, if they might handle it.
```js
this.sendNotification('HOTWORD_ACTIVATE', {
  asDetected: 'COMPUTER',
  config: {
    continuousRecording: true,
  },
  callback: (response) => {
    const filePath = response.filePath
    const fileUrl = response.fileUrl
    const hotword = response.hotword
    ...
  }
}
```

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
