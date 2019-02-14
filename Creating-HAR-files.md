[HAR (**H**TTP **Ar**chive) files][HAR] are [JSON][] files storing everything needed to “replay” a web browsing session (e.g. the act of clicking and reading through various posts in a forum).

[HAR]: https://en.wikipedia.org/wiki/.har
[JSON]: https://en.wikipedia.org/wiki/JSON

Transformer converts these files into a program that [load tests](https://en.wikipedia.org/wiki/Load_testing) the corresponding websites by replaying the recorded scenarios at large scale.

**Anyone can easily create HAR files using a web browser.**
Here, we use Chrome, but the steps for Firefox are extremely similar (and other browsers probably follow the same pattern).

# Record a scenario

1. __Prepare your scenario__ by thinking through the steps you want to execute.
1. Open __Chrome__ in either __Guest__ or __Incognito__ mode (it's important to have no cookies prior to starting).
1. Open the [Developer Tools][].
1. Open the __Network__ panel.
1. Select __Disable cache__ and __Preserve log__.
1. Clear the existing log by clicking the __Clear__ :no_entry_sign: button.
1. Ensure recording is enabled, the __Record__ button should be red  :red_circle: (click to toggle).
1. __Navigate__ to your target site by entering the URL in the address bar e.g. `https://www.zalando.de`, `https://www.zalando.de/damen-home/`, etc.
1. __Perform your scenario__ by clicking through the pages, filling in forms, clicking buttons, etc.

After each click/action, and before the next one, we recommend that you wait until the network panel stops showing activity. This ensures that all requests are properly recorded.

[Developer Tools]: https://developers.google.com/web/tools/chrome-devtools/network-performance/

# Save your scenario as HAR

Once you have finished performing your scenario:

1. __End recording__ by clicking the Record :red_circle: button.
1. __Right-click__ on any of the file names listed in the bottom pane of the Network panel.
1. Select __Save as HAR with content__.
1. __Save__ the file on your machine.

ℹ️  _You can view the details of the recorded HAR by simply drag-and-dropping it into the Chrome Developer Tools Network panel._