# MMM-Hotword2
MagicMirror module with Picovoice's Porcupine for Hotword detector. 

My previous `MMM-Hotword` module is deprecated due to `snowboy` hot-word detecting engine closing its service. Fortunately, PICOVOICE's Porcupine and its siblings are good enough and cheap. So I rebuilt the hot-word detector again.


## Install


### 1. Install `SOX` for the backbone audio framework.
You need to install `sox` at the beginning.
#### - For MacOS
```sh
brew install sox
```

#### - For most Linux distro's (including Raspbian)
```sh
sudo apt-get install sox libsox-fmt-all
```

#### - For Windows
**TODO** (Help needed.)

### 2. Install `MMM-Hotword2`
```sh
cd <MagicMirror Directory>/modules
git clone https://github.com/MMRIZE/MMM-Hotword2
cd MMM-Hotword2
npm install
```

### 3. Get PICOVOICE AccessKey
1. Join [PICOVOICE](https://picovoice.ai/) and get an accessKey. (`Forever-Free` plan might have some limitations but would be enough for private use.)
2. Open the `.env` file (or copy from `env.example`), then put the accessKey into it.
```env
## .env
PICOVOICE_ACCESS_KEY=#FILL_YOUR_ACCESS_KEY
```

## Configuration
```js
/* in config/config.js */
{
  module: "MMM-Hotword",
  position: "bottom_left",
  config: {
    verbose: true,
    hotwords: [
      { hotword: 'JARVIS' },
    ...
    // Everything is defined by default, but if you want to make a change, describe the properties here.
  },
},
```

|**property**|**default**|**description**|
|---|---|---|
|`verbose`|false|When you set it as `true`, more detailed information will be logged.|
|`startOnBoot`|true|Auto-start on the bootup.|
|`device`|-1|Mic index or name to use. System default device would have `-1`. You can see the device list in the log.|
|`sensitivity`|0.5|Default sensitivity of the mic to detect a voice. This value will be applied to all hot word definitions unless you re-define individually in a hot word.|
|`continuousRecording`|false|Default behaviour when the hot word is detected. This value will be applied to all hot word definitions unless you re-define individually in a hot word.|
|`restart`|false| After all jobs are done, restart the detector again. This could also be redefinable in each individual hot word.|
|`onDetect`| () => {} | CALLBACK Function. You can do your default job when any hot word is detected. (This would be overridable in each hotword definition.) |
|`languageModel`|null|For English, just leave as null. You may need this for non-English custom hotwords. <br/>e.g) 'porcupine_params_ko.pv' for Korean hotword.<br/>(Explained below)|
|`hotwords`|[...hotword objects]|Definitions of hotword. (Explained below)|
|`recorderFrameLenght`| 512 | **(For expert)** Generally you don't need to care about this. |
|`recorderBufferedFramesCount` | 50 | **(For expert)** Generally you don't need to care about this. |
|`tooShortRecording`| 1000 | (ms) When continuous recording is shorter than this, it will be ignored. |
|`tooLongRecording`| 60000 | (ms) Max continuous-recording length. |
|`soundThreshold`|0.1| 0 ~ 1 available. <br/>Ideally, 0 is absolutely silent, and the loudness of your voice will increase this value. <br/>This value may vary depending on your devices and environments. You may need many trials to find a proper value.|
|`silentFrames`|100| The count of continuous frames below `soundThreashold` to detect end-of-utterance silence. It may vary depending on your devices and environments. Usually, this 100 value will be around 1.5 sec.|
|`waitTimeout`| 30000 | (ms) Waiting for `continuousRecording` without voice will be stopped on this timer.|

> * **`recorderFrameLength`** is the length of the audio frames to receive and **`recorderBufferedFramesCount`** is the internal buffer size. 512 * 50 / 16000 (sample Rate) would be 1.6 sec. If this value is too low, buffer overflows could occur, and audio frames could be dropped. A higher value will increase memory usage.

### Individual Hotword definition
```js
hotwords: [
  {
    hotword: 'JARVIS' // Default config value would be applied to this hotword
  },
  {
    hotword: 'COMPUTER', // Or you can define each hotword separately.
    sensitivity: 0.5,
    continuousRecording: false,
    restart: true,
    onDetect: ({ helper, error, result, payload }) => {
      console.log("Detected hotword: 'COMPUTER'")
      helper.sendNotification('SHOW_ALERT', { message: `${result.hotword} detected.`})
    },
  },
  {
    hotword: 'MagicMirror',
    file: "MagicMirror.ppn", // For custom hotword, you need custom file name(.ppn)
  }
],
```
### Built-in Hotwords
These keywords are pre-defined. (When `languageModel` is used, these built-in hotwords will not work.)
```
  'ALEXA', 'AMERICANO', 'BLUEBERRY', 'BUMBLEBEE', 'COMPUTER',
  'GRAPEFRUIT', 'GRASSHOPPER', 'HEY_GOOGLE', 'HEY_SIRI', 'JARVIS',
  'OK_GOOGLE', 'PICOVOICE', 'PORCUPINE', 'TERMINATOR',
```

### Custom Hotwords
You can train your custom hotword on `picovoice` homepage. After downloading your custom `.ppn` file, put it into the `resources` directory of this module.

You need to describe the custom `.ppn` filename in the config.
```js
hotwords: [
  {
    hotword: "MagicMirror",
    file: "MagicMirror.ppn",
    ...
  },
  {
    hotword: "TurnOnCamera",
    file: "mycustomcommand1.ppn",
    ...
  },

],

```

#### Non-English Custom Hotwords
You may need an additional `model(.pv)` file for your trained `hotword(.ppn)` by non-English hotword.
Available language models are [here](https://github.com/Picovoice/porcupine/tree/master/lib/common).
You can download it from `github` page manually, or,
```sh
# For Korean hotword, you need porcupine_params_ko.pv
cd <MagicMirror Directory>/modules/MMM-Hotword2/resources
curl -L -O https://github.com/Picovoice/porcupine/raw/master/lib/common/porcupine_params_ko.pv
```
Then, you need additional configuration of the module.
```js
{
  module: "MMM-Hotword2",
  position: "bottom_right",
  config: {
    languageModel: "porcupine_params_ko.pv",
    hotwords: [
      {
        hotword: "거울아거울아"
        file: "korean_mirrormirror.ppn",
...
```

> 1. You cannot mix multi-language models for hot words at the same time. All custom hotwords used have to belong to one languageModel.
> 2. The default built-in hotwords like `COMPUTER` will not work with the Non-English model.


## `onDetect` callback function
You can define the job when the hotword is detected as a callback function.

```js
onDetect : async ({ helper, error, result, payload }) => {
  //Do your job.
  if (error) console.log(error)
  helper.sendNotification('SHOW_ALERT', { title: 'Hotword Detected', message: `Hotword ${result.hotword} is detected!` })
  ...
},
```
### `error`
If the detector encounters an error, this object will be returned.

### `result`
Usually, it will carry the found hotword. If you set `continuousRecording`, it will also deliver `filePath` and `fileUrl`.
```js
{
  hotword: 'COMPUTER',
  continuousRecording: true,
  onDetect: ({helper, result}) => {
    console.log(result)
    /* This will show some info like this.
    {
      hotword: 'COMPUTER',
      filePath: '/somewhere/path/to/storage/something.wav',
      fileUrl: 'modules/MMM-Hotword2/storage/something.wav',
    }
    */
  },
},
```

### `payload`
It will carry the original config values. You may not need this generally. You can use these values to check which condition this detector works on.
```js
onDetect: ({ payload }) => {
  console.log(payload)
  /*
    hotwords: [ ... ],
    device: -1,
    continuousRecording: false,
    languageModel: null,
    ...
  */
},
```
### `helper`
You can use this `helper` object to do various jobs with the detected hotword. It has a few methods;
#### `helper.sendNotification(notification, payload)`:void
#### `helper.getModules()`:array of MMmodules
#### `helper.getModule(moduleName)`:MMmodule
#### `helper.shellExec(scriptText)`:promise(text)
```js
onDetect: async ({ helper, error, result, payload }) => {
  if (error) return
  const clock = helper.getModule('clock')
  clock.hide()
  const message = await helper.shellExec(`date '+%A %W %Y %X'`)
  helper.sendNotification('SHOW_ALERT', { title: `Hotword command - ${result.hotword}`, message: message, timer: 5000 })
  setTimeout(() => clock.show(), 5000)
},
```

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
