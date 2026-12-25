<p align="center"><img src="assets/banner.svg" width="100%" alt="Virtual Tourist: Drop a pin anywhere on Earth and see photos taken there"></p>

> *A learning project from 2017, kept for reference and no longer maintained. Newer work is on [the project map](https://sharathsrini.github.io/map/).*

Travel without leaving your chair. Long-press anywhere on the map to drop a pin, tap the pin, and the app downloads photos taken near that spot from Flickr. Pins and photos are saved, so they are still there next time, even offline. Tap a photo to remove it, or ask for a fresh set.

### How it works

```mermaid
flowchart LR
    L["Long press<br/>on the map"] --> P[("Pin<br/>Core Data")]
    P --> F["Flickr search<br/>by latitude / longitude<br/>random page"]
    F --> C[("Photos<br/>Core Data")]
    C --> G(["Photo album<br/>collection view"])
    G -->|new collection| F
```

| Part | Files |
|---|---|
| Map and pins | `TourMapViewController`, `VTLongPressGR`, `CoreDataMapViewController` |
| Photo album | `PhotoTourViewController`, `CoreDataCollectionViewController` |
| Flickr client | `FlickrClient`, `FlickrConvenience`, `FlickrConstants` |
| Storage | `CoreDataStack`, `Pin` and `FlickrPhoto` entities |

### Run it

Get a free API key from Flickr, put it in `Secrets.swift` in place of `YOUR_FLICKR_KEY`, open `Virtual Tourist/Virtual Tourist.xcodeproj` in Xcode and run. The spec is in [`virtual_tourist.pdf`](virtual_tourist.pdf). Built for the Udacity iOS Developer course.

### Credits

Built for Udacity's iOS Developer course, from its project brief. `GCDBlackBox.swift` and parts of the Flickr client are by Jarrod Parkes for Udacity. `FlickrPhotoResult.swift` and `FlickrPhotoSearchResults.swift` are by Jacob Foster Davis. Their names stay in the file headers.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
