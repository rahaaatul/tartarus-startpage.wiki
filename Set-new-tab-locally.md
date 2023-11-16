# Chromium Browsers

0. Download zip file from the repo & extract it to a folder.

![image](https://github.com/rahaaatul/tartarus-startpage/assets/86149861/7ee53455-3e78-4079-ba17-57b3656f088e)

1. Go to your browser's extensions page and click the Developer mode checkbox on the top right.

![image](https://github.com/rahaaatul/tartarus-startpage/assets/86149861/a674984b-f799-4f1d-96b9-d524764d3791)


2. Click the Load unpacked button

![image](https://github.com/rahaaatul/tartarus-startpage/assets/86149861/b5b3b34c-3c6f-461e-afc5-9f07442e3b3c)


3. Navigate to the startpage folder and click select folder

![image](https://github.com/rahaaatul/tartarus-startpage/assets/86149861/0a753f65-4d66-409c-8475-a27d2461adbf)

4. You're done

# Firefox Browser

0. Download zip file from the repo & extract it to a folder.

![image](https://github.com/rahaaatul/tartarus-startpage/assets/86149861/7ee53455-3e78-4079-ba17-57b3656f088e)

1. Go to `C:\Program Files\Mozilla Firefox`
2. Create `mozilla.cfg` and paste it in:

```
//
var {classes:Cc,interfaces:Ci,utils:Cu} = Components;

/* set new tab page */
try {
  Cu.import("resource:///modules/AboutNewTab.jsm");
  var newTabURL = "file:///C:/Users/Administrator/Documents/Startpage/tartarus/index.html";
  AboutNewTab.newTabURL = newTabURL;
} catch(e){Cu.reportError(e);} // report errors in the Browser Console
```

2.1 Copy the location to your extracted startpage directory and replace with `file:///C:/Users/Administrator/Documents/Startpage/tartarus/index.html`.

3. Go to `C:\Program Files\Mozilla Firefox\defaults\pref\` and create `autoconfig.js`
4. Paste this in `autoconfig.js`

```
//
pref("general.config.filename", "mozilla.cfg");
pref("general.config.obscure_value", 0);
pref("general.config.sandbox_enabled", false);
```

5. Save and open Firefox. 😉