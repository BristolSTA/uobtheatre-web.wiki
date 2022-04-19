The UOBTheatre frontend includes publicity screen functionality that provides web-based e-signage, suitable for displaying on monitors and screens at venues.

The publicity screen:
* Will show details of upcoming productions on a slide-show basis
* Provides specialized screens for when a performance is currently active (e.g. when doors are close to opening, whilst doors are opening, etc)
* Refresh their data automatically every 2 hours

## Usage
The publicity screen app is available at `/publicity-screen/<venues>`, where `<venues>` is a comma-delimited list of venue slugs which represent where the publicity screen is located. They are currently designed for landscape screens only - nominally 16:9.

For example `/publicity-screen/the-winston-theatre,the-pegg-theatre` will give a publicity screen that is configured for the box office for The Winston or Pegg Theatres.

By default, publicity screens (when no performance is active) will show a slide-show of **all** upcoming productions - this includes productions that might not be located at the given venue. To disable this, and only show marketing for productions at the given venues, append `?onlyTheseVenues=true` to the URL.


## Example Screens
Note that these are all rendered in the code - they might have changed/not be up to date, and are for illustrative purposes only

<img src="https://user-images.githubusercontent.com/17804618/164093312-dfba15fc-8b56-4b9e-a32f-4472bfc9413b.png" width="600">
<img src="https://user-images.githubusercontent.com/17804618/164094514-6890d633-66cb-4d59-b1eb-f8eaef29e19e.png" width="600">
<img src="https://user-images.githubusercontent.com/17804618/164094786-8594d6d1-94f2-4a39-9bcd-c1269270060e.png" width="600">
<img src="https://user-images.githubusercontent.com/17804618/164094868-e9f319f4-f231-4754-881c-a426578d4d06.png" width="600">

