```js
const {
  part = "KJ668651.1" || "BBa_E0040" || PUC || "ATCG", // part input
  annotate = true || false, // whether or not to use our lambda auto-annotate
  viewer = "circular" || "linear" || "both", // type of viewer to show
  showAnnotations = true || false, // whether or not to show annotations
  showComplement = true || false, // whether or not to show complement strand
  showIndex = true || false, // whether or not to show index (numbers and line)
  zoom = { linear: 0 - 100 }, // zoom under 50 is zoom out, zoom above 50 is zoom in
  colors = ["#85A6FF", "#FFFFF"], // color hex codes for annotation colors
  onSelection = selectionObject => {}, // used to return, log, or do something to selection
  onSearch = searchResults => {}, // used to return, log, or do something to search results
  searchNext = {
    key: "",
    meta: true || false,
    ctrl: true || false,
    shift: true || false,
    alt: true || false
  }, // key binding for toggling next search result highlight, defaults to none
  searchQuery = { query: "", mismatch: 0 }, // search query
  backbone = "pSB1C3", // name of a BioBrick backbone, or a custom backbone string
  enzymes = ["AciI"] // list of enzymes for which to search for and display cutsites
} = viewerOptions;
```

# `part` :

- NCBI accession number (`string`)
- BioBrick accession number (`string`)
- sequence string supports `{atcguyrwskmdvhbxnATCGUYRWSKMDVHBXN}` (`string`)
- HTML file input (`FileList` or `File`):
  - FASTA format (.seq, .fa, .fas, .fasta)
  - GENBANK format (.gb, .gbk, .genbank, .ape)
  - SNAPGENE format (.dna)
  - JBEI format
  - SBOL 1.0 and SBOL 2.0 formats
  - Benchling format
  - BioBricks
- part `object` of the form:

```json
{
  "name": "some part",
  "seq": "AtCg",
  "compSeq": "tAgC",
  "annotations": [
    {
      "start": 1,
      "end": 4,
      "direction": "REVERSE",
      "name": "a fragment"
    }
  ]
}
```

**NOTE** that this library currently assumes that your sequence has only `ATCGatcg` nucleotides. It may render wildcard nucleotides but wildcards will not be recognized by the search functionality if they are a part of the sequence. (see [searchQuery](#searchquery) for searching the sequence).

There are no default values for this option. A part input is minimally necessary to initialize a viewer and use this library.

# `annotate`:

`boolean` **true** or **false**. If true will try to connect to Lattice's BLAST endpoint to find annotations for the imported part. Requires internet connection. Needs to be turned on (**true**) in order to see BioBrick prefixes and suffixes.

Defaults to **false**.

# `viewer`:

`string` **circular**, **linear**, or **both**. Will determine whether to render part in the circular plasmid viewer, linear sequence viewer, or a side-by-side view with both.

Defaults to **both**.

# `showAnnotations`:

`boolean` **true** or **false**. If true will show annotations on the viewers.

Defaults to **true**.

# `showComplement`:

`boolean` **true** or **false**. If true will show the complement strand nucleotide bases in addition to the sequence strand nucleotide bases in Linear Sequence viewer. Has no effect on the Circular Plasmid viewer where neither the sequence nor the complement strand bases can be seen.

Defaults to **true**.

# `showIndex`:

`boolean` **true** or **false**. If true will show an axis with the index numbers of the nucleotide bases.

Defaults to **true**.

# `zoom`:

`object` that numerates zoom values for viewers.

Both sub-options in the zoom option are optional so you can use `{circular: 0}` or `{linear:50}` individually. Circular zoom is currently not supported and thus the `circular` option will not affect the viewers in any way. The `linear` option will zoom out the Linear Sequence viewer for numbers below 50 and zoom in for numbers above 50.

Defaults to:

```js
{
circular: 0,
linear: 50
}
```

# `colors`:

`array` of colors to be used for annotations. Annotations are rendered with a random color from a set of defined colors. The library currently explicitly supports hex code color options, but other color options may be inherently supported.

Defaults to:

```js
[
  "#9DEAED", // cyan
  "#8FDE8C", // green
  "#CFF283", // light green
  "#8CDEBD", // teal
  "#F0A3CE", // pink
  "#F7C672", // orange
  "#F07F7F", // red
  "#FAA887", // red-orange
  "#F099F7", // magenta
  "#C59CFF", // purple
  "#6B81FF", // blue
  "#85A6FF" // light blue
];
```

# `onSelection`:

`function` to be applied to the selection information. The function you specify will have access to the `selection` object as its only parameter.

Example for a random drag selection

```js
{
  "ref": "",
  "sequenceMeta": {
    "sequence": "aggcggtttgcgtattgggcgctcttccgcttcctcgctcactgactcgctgcgctcggtcgttcggctgcggcgagcggtatcagctcactcaaaggcggtaatacggttatccacagaatcaggggataacgcaggaaagaacatgtgagcaaaaggccagcaaaaggccaggaaccgtaaaaaggccgcgttgctggcgtttttccataggctccgcccccctgacgagcatcacaaaaatcgacgctcaagtcagaggtggcgaaacccgacaggactataaagataccaggcgtttccccctggaagctccctcgtgcgctctcctgttccgaccctgccgcttaccggatacctgtccgcctttctcccttcgggaagcgtggcgctttctcatagctcacgctgtaggtatctcagttcggtgtaggtcgttcgctccaagctgggctgtgtgcacgaaccccccgttcagcccgaccgctgcgccttatccggtaactatcgtcttgagtccaacccggtaagacacgacttatcgccactggcagcagccactggtaacaggattagcagagcgaggtatgtaggcggtgctacagagttcttgaagtggtggcctaactacggctacactagaaggacagtatttggtatctgcgctctgctgaagccagttaccttcggaaaaagagttggtagctcttgatccggcaaacaaaccaccgctggtagcggtggtttttttgtttgcaagcagcagattacgcgcagaaaaaaaggatctcaagaagatcctttgatcttttctacggggtctgacgctcagtggaacgaaaactcacgttaagggattttggtcatgagattatcaaaaaggatcttcacctagatccttttaaattaaaaatgaagttttaaatcaatctaaagtatatatgagtaaacttggtctgacagttaccaatgcttaa",
    "GC": 51.074718526100305,
    "Tm": 85
  },
  "selectionMeta": {
    "type": "",
    "start": 650,
    "end": 1627,
    "selectionLength": 977,
    "clockwise": true
  }
}
```

If the selection is an annotation (generated by clicking on an annotation) there will additionally be a `feature` field containing information about the annotation. The `ref` field is the id the `svg` element of the drawn annotation.

```js
{
  "ref": "lxcC1L3M4z",
  "sequenceMeta": {
    "sequence": "ctatgcggcatcagagcagattgtactgagagtgcaccatatgcggtgtgaaataccgcacagatgcgtaaggagaaaataccgcatcaggcgccattcgccattcaggctgcgcaactgttgggaagggcgatcggtgcgggcctcttcgctattacgccagctggcgaaagggggatgtgctgcaaggcgattaagttgggtaacgccagggttttcccagtcacgacgttgtaaaacgacggccagtgccaagcttgcatgcctgcaggtcgactctagaggatccccgggtaccgagctcgaattcgtaatcatggtcat",
    "GC": 55.24691358024691,
    "Tm": 85
  },
  "selectionMeta": {
    "type": "ANNOTATION",
    "start": 133,
    "end": 457,
    "selectionLength": 324,
    "clockwise": true
  },
  "feature": {
    "id": "lxcC1L3M4z",
    "color": "#8FDE8C",
    "name": "lacZ fragment",
    "type": "CDS",
    "start": 133,
    "end": 457,
    "direction": "REVERSE"
  }
}

```

Defaults to:

```js
selection => {
  console.log(selection);
};
```

For an example on how to practically use the selection information see [seqviz-demo](https://github.com/Lattice-Automation/seqviz-demo/blob/master/public/index.html).

# `onSearch`:

`function` to be applied to the search results. The function you specify will have access to the results object as its only parameter.

Example of a search result:

```js
{
  "searchResults": [
    {
      "start": 728,
      "end": 733,
      "row": 0,
      "index": 0
    },
    {
      "start": 1788,
      "end": 1793,
      "row": 0,
      "index": 1
    },
    {
      "start": 1980,
      "end": 1985,
      "row": 0,
      "index": 2
    },
    {
      "start": 2774,
      "end": 2779,
      "row": 0,
      "index": 3
    }
  ],
  "searchIndex": 0
}
```

The start and end are the indices encapsulating the substring match for the search query. The row is `0` for sequence strand and `1` for complement strand. The index is for tabulation (see [searchNext](#searchnext)).

Defaults to:

```js
results => {
  console.log(results);
};
```

# `searchNext`:

`object` used to set the key binding for tabulating search results (focus highlighting sequential search highlights).

This library tries to keep default key bindings to a minimum so there are no key bindings to tabulating the search results, but you can set your own by passing the key binding to `searchNext`.

Defaults to:

```js
{
    key: "",
    meta: false,
    ctrl: false,
    shift: false,
    alt: false
}
```

You can use any keyboard key that is not `ArrowLeft`, `ArrowRight`, `ArrowUp`, or `ArrowDown`. Find the key name for your key press at [keycode.info](https://keycode.info/). This library uses the `event.key` for key bindings. If you want to make `searchNext` a special key binding e.g. `shift + A`, or `alt + .` you can specify your special key with value `true`.

# `searchQuery`:

`object` to specify a subsequence search to be conducted on the imported part.

Defaults to:

```js
{ query: "", mismatch: 0 }
```

`query` is a string subsequence. The search functionality supports the following common nucleotide wildcards:

```js
{
  y: [ c: "c", t: "t" },
  r: { a: "a", g: "g" },
  w: { a: "a", t: "t" },
  s: { g: "g", c: "c" },
  k: { t: "t", g: "g" },
  m: { c: "c", a: "a" },
  d: { a: "a", g: "g", t: "t" },
  v: { a: "a", c: "c", g: "g" },
  h: { a: "a", c: "c", t: "t" },
  b: { c: "c", g: "g", t: "t" },
  x: { a: "a", c: "c", g: "g", t: "t" },
  n: { a: "a", c: "c", g: "g", t: "t" }
}
```

`mismatch` is an `int` numeration of the amount of mismatch leeway the search should have. A mismatch of `1` will will allow for one base to not match the `query`.

# `backbone`:

`string` addition to main sequence. This is a feature specific to BioBricks. The library currently supports `BBa_K1362091`, `BBa_K823055`, `pSB1A3`, `pSB1A7`, `pSB1AC3`, `pSB1AK3`, `pSB1AT3`, `pSB1C3`, `pSB1K3`, `pSB1T3` as specified at [parts.igem.org](https://parts.igem.org/Plasmid_backbones/Assembly). To use the backbone simply specify the backbone name (case insensitive) as a string like so

```js
{
  backbone: "BBa_K1362091";
}
```

Custom backbones are also minimally supported. Any sequence string you input (`ATCGatcg`) can be used as the backbone.

Defaults to **`""`**.

# `enzymes`:

`array` of enzymes to show cut sites for. The library supports the full list of NEB enzymes. To search for their cut sites simply specify their name as a string in the array.

```js
{
  enzymes: ["AciI", "BsaI"];
}
```

Defaults to **`[]`**.