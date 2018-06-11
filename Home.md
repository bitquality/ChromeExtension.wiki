Welcome to the ChromeExtension wiki!

`// check for any settings`
  `chrome.storage.sync.get({`
    `ezApiKey: ''`
  `}, function(settings) {`
    `ezApiKey = settings.ezApiKey;`
  `});`
