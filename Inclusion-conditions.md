For StreetComplete we have some inclusion conditions on crops, I'd, like to describe in pseudo-code here:

Requirements for inclusion:
```
(
  grown-on-orchard OR
  satellite-image-of-crop-can-be-confused-with-orchards OR
  grown-in-fruit-gardens
) AND (
  crop-is-perennial OR
  crop-is-planted-in-monocultures
)
```

This can be simplified down into two criterias:
* [ ] is perennial/always grown in monoculture
* [ ] is grown on orchards/satellite images can be confused with orchards OR is grown in fruit gardens