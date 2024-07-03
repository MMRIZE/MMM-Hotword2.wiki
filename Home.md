# MMM-Hotword2
MagicMirror module with Picovoice's Porcupine for Hotword detector. 

My previous `MMM-Hotword` module is deprecated due to `snowboy` hot-word detecting engine closing its service. Fortunately, PICOVOICE's Porcupine and its siblings are good enough and cheap. So I rebuilt the hot-word detector again.


## [[Installation]]

## [[Configuration]]







## Control by Notification (For expert)
### Incoming Notification `HOTWORD_ACTIVATE` **(payload : {...configs, callback})**
3rd party module can activate the detector with a notification `HOTWORD_ACTIVATE`.

> When the `MMM-Hotword2` is already activating (listening to the user's voice) at that moment, this notification would be ignored. (`callback` will be called with `error`)

```js
/* MMM-SomeModule */
this.sendNotification('HOTWORD_ACTIVATE', {
  config: {
    hotwords: [
      {
        hotword: 'DO_SOMETHING',
        onDetect: () => { ... }
      },
      {
        hotword: 'DO_OTHERTHING',
        onDetect: () => { ... }
      }
    ],
    restart: false,
    sensitivity: 0.6, // You can redefine any configs for this activation.
  },
  callback: ({ error, result, payload }) => {
    // This callback is only once executed when any hotword is detected at first.
    // Generally, this callback could be used to check whether the module works at first time.
    if (error) ...
  },
  /* asDetected: 'COMPUTER' */ 
})
```
This notification can carry some data objects as parameters of `payload` during this active session. It would be used for a dedicated hotword detector for the specific 3rd party module. When the payload is omitted, the default configuration of MMM-Hotword2 will be applied.

#### `config`
3rd party module can reconfigure the behaviour of `MMM-Hotword2` with this payload.

#### `callback`
The result of activation (error or detection) will execute this callback function.

#### `asDetected`
When this parameter is set as one of hotwords, the voice of the user would be recorded directly without hotword detection. It is used when you need only the voice recording. (When the recording ends, `onDetect` of that hotword and `callback` will be executed.)


### Incoming Notification `HOTWORD_DEACTIVATE`
3rd party module can deactivate the detector with this notification. Usually, this will be used to release a mic.
```js
/* MMM-SomeModule */
this.sendNotification('HOTWORD_DEACTIVATE')
```

### Outgoing Notification `HOTWORD_READY`
3rd party module can know that `MMM-Hotword2` is ready to work.

### Outgoing Notification `HOTWORD_DEACTIVATED`
3rd party module can know that `MMM-Hotword2` is now deactivated. (the mic is released.)

> Usually, your device may have only one mic. So you should carefully manage the mic occupation.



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
