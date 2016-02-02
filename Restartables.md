Any background task can be wiped out by Android at any moment. If we want to deliver a seamless and solid user experience, we need to restart them automatically. 

Nucleus has several methods for restarting background tasks: `restartableFirst`, `restartableLatestCache` and `restartableReplay`. They differ by the way they deliver background task results from Presenter into View.

`First` delivers only the first value:

![](https://github.com/konmik/nucleus/blob/images-wiki/images/first.png)

`LatestCache` delivers only the last value and it also caches it to re-deliver it every time View becomes attached to Presenter.

![](https://github.com/konmik/nucleus/blob/images-wiki/images/latest_cache.png)

`Replay` delivers all values and it replays them all every time View becomes attached to Presenter.

![](https://github.com/konmik/nucleus/blob/images-wiki/images/replay.png)