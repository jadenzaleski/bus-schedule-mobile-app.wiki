### Preface

The client has requested an interactive map interface to be one of the features to be prioritized for our application. They expressed that it was an extremely helpful feature to have on the existing app which they have been using for the time being. This page will hold all of our research pertaining to implementing a map interface.

---

### Option 1: Mapbox

Link: [Mapbox](https://www.mapbox.com/)

Mapbox is a fully comprehensive map interface technology. It offers a variety of solutions and resources, including APIs and SDKs, for various offerings, including navigation, routing, traffic updates, and much more. It is also compatible with JavaScript flavors such as _React_ and _Angular_. Mapbox also offers both web and mobile solutions for certain features.

Mapbox offers both web and mobile implementation and support for its mapping features. However, when it comes to navigation and more specific options (such as turn-by-turn routing), it only offers SDKs for either iOS or Android platforms (and not for the web). Conclusively, while you may be able implement a map in your webpage, it does not appear that you can directly navigate on a web application.

Mapbox pricing is dependent on either a) the number of active monthly users, b) the number of monthly requests, or c) the number of monthly trips. Due to the expected nature of the usage of our application, we will need to consider whether the options available in the "free tier" of pricing will work or not. More info on pricing can be found [here](https://www.mapbox.com/pricing) on Mapbox's website. 

---

### Option 2: TomTom

Link: [TomTom](https://developer.tomtom.com/)

Like MapBox, TomTom offers both navigation and mapping SDKs for prospective users. However, it also does not support web navigation, instead only offering solutions for iOS and Android platforms. 

TomTom has extensive documentation that is easily accessible, along with basic video tutorials and additional resources. This may make it easier to implement into our application in the initial phases.

For more info on TomTom pricing, refer to the page [here](https://developer.tomtom.com/store/maps-api). 