## Part Cache
This library caches parts fetched from NCBI and iGem (see `viewerOptions` [`part`](https://github.com/Lattice-Automation/seqviz#part-)) so that they can be viewed even if you lose internet connection. These parts are cached in your browser's local storage as cookies with keys of the format `seqviz-cache-${accession-id}`. If you would like to refetch a part for whatever reason, simply delete the cookie for the part you want to reload and initialize the viewer with the accession id again.

## Annotation Color Cache
If you have annotations on your parts seqviz will also cache the colors of your annotations so that they remain consistent between refreshes. These are stored in cookies with keys of the format `seqviz-cache-${partName}-annotation-${annotationName}-color`. If you do not like the colors assigned to your annotations or have added an array of custom colors, delete the cookies corresponding to the annotations you want to refresh and re-intialize the viewer.

## Deleting Cookies
If you need help deleting your cookies here are some helpful guides: [Deleting Cookies on Major Browsers](https://www.lifewire.com/how-to-delete-cookies-2617981).

For people running Chrome developer tools the cookies can be found under the `Application` tab under `Storage` > `Local Storage` > `${your domain}`.
