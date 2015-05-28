This page documents how networks can be formally specified using [JSON] objects.

Before defining the specification format, let us first review some basic conventions.

We use the following abbreviations:

  * `BOOL` means either the constant `false` or `true`;
  * `NUM` is any natural number;
  * `PROB` means a real number between `0` and `1`. Both decimal (e.g. `0.387`)and scientific (e.g. `38.7E-2`) notations are accepted;
  * `ID` means a string, delimited using double quotes as for instance `"Hi I am a string!"`. A string can contain any UNICODE character. Be aware that `\` acts as an escape character.

In JSON, a *list* of items is expressed with square brackets and commas, i.e. `[ITEM1, ITEM2, ... , ITEMn]`. For instance, the following is a list of three strings: `["labor", "flows", "rocks"]`. Items can be any JSON value (even lists themselves).

A JSON *object* is similar to a record in C or a dict literal in Python.
It consists of a collection of *fields*, each associated to a JSON value (which in turn can be a JSON object or list, etc).
The syntax uses curly braces: `{ "labor": VAL1, "flows": VAL2 }` defines an object with two fields named `labor` and `flows`.
Note that:

  * a field name is specified using the string syntax
  * the order of appearance of the fields is irrelevant
  * there cannot be two fields with the same name in the same object

Also note that white-space can be used quite liberally and its judicious use can improve readability of the specification.

## Network specifications

A *network specification* consists of a JSON object of the form

```json
{
  "isHiringProb": PROB,
  "firms": FIRMS_SPECS,
  "links": LINKS_SPECS,
  "firm_default": FIRM_SPEC,
  "worker_default": WORKER_SPEC
}
```

Of these fields, none is mandatory; when they are omitted, default values are used (see [Defaults](#defaults) for more info).

### Hiring probability

The parameter `isHiringProb` can be set to a real number representing the probability that a firm is hiring. It defaults to `0.5` (50%).

### Firm specification

The value of the `firms` field has the following shape:

```json
{
  ID1: FIRM_SPEC,
  ID2: FIRM_SPEC,
  ...
  IDn: FIRM_SPEC,
}
```

where each `ID1`...`IDn` is a string representing the unique identifier associated with each firm.

A `FIRM_SPEC` is an object of the form:

```json
{
  "hireProb": PROB,
  "fireProb": PROB,
  "isHiring": BOOL,
  "color": COLOR,
  "neighbors": [ID1, ..., IDk],
  "workers": WORKER_SPEC
}
```

If omitted, the first four parameters are inherited from the `firm_default` field of the network specification. When `neighbors` or `workers` are omitted, they are assumed to be the empty list.

The `isHiring` parameter specifies the initial state of the firm.

The `color` field associates a color with the firm. If unspecified it is inherited from `firm_default`. If the default is left unspecified (or set to `null`), an arbitrary color will be chosen by the application.

The `neighbors` field takes a list of strings as value. The strings represent the ids of the firms connected to the current one.
This field can be omitted and links can be specified using the `links` field of the network specification. If both `neighbors` and `links` indicate that some firms are connected, the meaning of the specification will be the union of the two indications.

The `workers` field specifies the workforce associated with the firm.
When omitted, the firm has no workers.

### Worker specification

The workforce of a firm is described using worker specifications.
A worker specification can have one of two forms:

 1. a list of objects
 2. a natural number

In the first case, each item in the list is an object of the form:

```json
{
  "num": NUM,
  "searchingProb": PROB,
  "employed": BOOL
}
```

The field `num` defines the number of identical workers to be created with the characteristics specified by the other fields.
It can be omitted and defaults to `1`. 

The `searchingProb` field represents the probability with which the worker will look for jobs if unemployed.
The `employed` field determines the initial state of the worker(s).
These two fields can be omitted and their default value is then fetched from the `worker_default` field of the network specification.

In the second case, a natural number `N` is interpreted as the specification `[{ "num": N }]` (thus inheriting the missing fields from `worker_default`).

### Link specifications

The connection structure of the network can be fully specified using the `neighbors` field of the firms specifications.
One may prefer to put this information in a separate section; the (optional) `links` field of a network specification allows exactly this.

A link specification consists of a JSON object of the form

```json
{
  ID1: [ID, ID, ... ID],
  ID2: [ID, ID, ... ID],
  ...
  IDn: [ID, ID, ... ID]
}
```

where the list associated with each id is the list of its neighbors.
An association `ID1: ID2` is interpreted as `ID1: [ID2]`.

When both the `neighbors` fields of firm specifications and the `links` field are used, the combined specification is the union of the neighbors.
For example

```json
{
  "firms": {
    "A": {"neighbors": ["B", "C"], ... },
    ...
  },
  "links": {
    "A": ["C", "D"],
    ...
  },
  ...
}
```

will link firm `A` with `B`, `C` and `D`.

Note that

 * self links have no effect;
 * linking two firms multiple times has the same effect of linking them once;
 * links are undirected, i.e. symmetric. Setting `B` as a neighbor of `A` is the same as setting `A` as a neighbor of `B`. A practical convention to avoid specifying the same link multiple times is to only include a neighbor X in the list of a firm Y if X < Y, for some total order < (for example lexical order).

## Defaults

The `isHiringProb` parameter defaults to 0.5 when omitted.

When `firms` or `links` are not specified, they are assumed to be empty, i.e. `{}`.

The default value for `firm_default` is

```json
{
  "hireProb": 0.8,
  "fireProb": 0.1,
  "isHiring": true,
  "color": null
}
```

The default value for `worker_default` is

```json
{
  "searchingProb": 1,
  "employed": true
}
```

## Examples

A simple example:

```json
{
  "firms": {
    "A": {"workers": [{"num": 50, "employed": true}, {"num": 60, "employed": false}]},
    "B": {"workers": 40, "fireProb": 0.8}
  },
  "links": {
    "A": ["B"]
  },
  "firm_default": {"fireProb": 0.2},
  "worker_default": {"employed": false}
}
```

defines a network of two linked firms `A` and `B`.
Firm `A` will have `fireProb` set to `0.2` by virtue of `firm_default`.
Firm `B` instead overwrites the default setting `fireProb` to `0.8`.
Firm `A` will have 50 employees and 60 unemployed affiliates.
Firm `B` has 40 unemployed affiliates; they are unemployed by virtue of `worker_default`.

Another, longer, example:

```json
{ 
  "isHiringProb": 0.8, 

  "firms": {
    "firm31-sector2-age1": {
      "neighbors": ["firm27-sector2-age2", "firm53-sector3-age2", "firm25-sector2-age1", "firm28-sector2-age3", "firm35-sector2-age1"],
      "color": "orangered"
    },
    "firm29-sector2-age2": {
      "neighbors": ["firm8-sector1-age3", "firm32-sector2-age2"],
      "color": "orangered"
    },
    "firm10-sector1-age1": {
      "neighbors": ["firm16-sector1-age3", "firm12-sector1-age2", "firm6-sector1-age2", "firm8-sector1-age3", "firm19-sector1-age3", "firm18-sector1-age2", "firm4-sector1-age3", "firm44-sector3-age2", "firm5-sector1-age3"],
      "color": "dodgerblue"
    },
    "firm50-sector3-age3": {
      "neighbors": ["firm42-sector3-age2", "firm48-sector3-age2", "firm49-sector3-age2", "firm52-sector3-age2", "firm24-sector2-age2", "firm41-sector3-age2", "firm44-sector3-age2", "firm58-sector3-age2"],
      "color": "forestgreen"
    },
    "firm21-sector2-age3": {
      "neighbors": ["firm38-sector2-age3", "firm40-sector2-age3"],
      "color": "orangered"
    },
    "firm8-sector1-age3": {
      "neighbors": ["firm14-sector1-age3", "firm11-sector1-age3", "firm10-sector1-age1", "firm45-sector3-age3", "firm6-sector1-age2", "firm1-sector1-age3", "firm15-sector1-age1", "firm29-sector2-age2", "firm9-sector1-age2", "firm7-sector1-age1", "firm12-sector1-age2", "firm3-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm25-sector2-age1": {
      "neighbors": ["firm31-sector2-age1", "firm36-sector2-age2", "firm19-sector1-age3"],
      "color": "orangered"
    },
    "firm12-sector1-age2": {
      "neighbors": ["firm10-sector1-age1", "firm6-sector1-age2", "firm8-sector1-age3", "firm39-sector2-age1", "firm13-sector1-age2", "firm1-sector1-age3"],
      "color": "dodgerblue"
    },
    "firm7-sector1-age1": {
      "neighbors": ["firm16-sector1-age3", "firm6-sector1-age2", "firm8-sector1-age3", "firm19-sector1-age3", "firm4-sector1-age3", "firm5-sector1-age3", "firm1-sector1-age3"],
      "color": "dodgerblue"
    },
    "firm46-sector3-age3": {
      "neighbors": ["firm45-sector3-age3", "firm42-sector3-age2", "firm58-sector3-age2", "firm52-sector3-age2", "firm54-sector3-age2", "firm57-sector3-age2", "firm55-sector3-age1"],
      "color": "forestgreen"
    },
    "firm60-sector3-age2": {
      "neighbors": ["firm43-sector3-age2", "firm23-sector2-age2", "firm42-sector3-age2", "firm48-sector3-age2", "firm54-sector3-age2", "firm44-sector3-age2", "firm58-sector3-age2", "firm13-sector1-age2", "firm57-sector3-age2"],
      "color": "forestgreen"
    },
    "firm23-sector2-age2": {
      "neighbors": ["firm16-sector1-age3", "firm60-sector3-age2"],
      "color": "orangered"
    },
    "firm16-sector1-age3": {
      "neighbors": ["firm10-sector1-age1", "firm59-sector3-age1", "firm18-sector1-age2", "firm7-sector1-age1", "firm5-sector1-age3", "firm3-sector1-age1", "firm23-sector2-age2"],
      "color": "dodgerblue"
    },
    "firm14-sector1-age3": {
      "neighbors": ["firm8-sector1-age3", "firm3-sector1-age1", "firm9-sector1-age2", "firm36-sector2-age2", "firm4-sector1-age3"],
      "color": "dodgerblue"
    },
    "firm11-sector1-age3": {
      "neighbors": ["firm8-sector1-age3", "firm4-sector1-age3", "firm17-sector1-age1", "firm9-sector1-age2", "firm55-sector3-age1", "firm1-sector1-age3"],
      "color": "dodgerblue"
    },
    "firm56-sector3-age1": {
      "neighbors": ["firm43-sector3-age2", "firm51-sector3-age1", "firm45-sector3-age3", "firm48-sector3-age2", "firm42-sector3-age2", "firm53-sector3-age2", "firm17-sector1-age1", "firm47-sector3-age1"],
      "color": "forestgreen"
    },
    "firm53-sector3-age2": {
      "neighbors": ["firm43-sector3-age2", "firm31-sector2-age1", "firm56-sector3-age1", "firm42-sector3-age2", "firm49-sector3-age2", "firm54-sector3-age2", "firm57-sector3-age2", "firm59-sector3-age1"],
      "color": "forestgreen"
    },
    "firm19-sector1-age3": {
      "neighbors": ["firm5-sector1-age3", "firm7-sector1-age1", "firm1-sector1-age3", "firm10-sector1-age1", "firm25-sector2-age1"],
      "color": "dodgerblue"
    },
    "firm52-sector3-age2": {
      "neighbors": ["firm50-sector3-age3", "firm45-sector3-age3", "firm42-sector3-age2", "firm41-sector3-age2", "firm57-sector3-age2", "firm46-sector3-age3", "firm59-sector3-age1"],
      "color": "forestgreen"
    },
    "firm37-sector2-age1": {
      "neighbors": ["firm58-sector3-age2", "firm15-sector1-age1"],
      "color": "orangered"
    },
    "firm38-sector2-age3": {
      "neighbors": ["firm21-sector2-age3", "firm36-sector2-age2"],
      "color": "orangered"
    },
    "firm33-sector2-age3": {
      "neighbors": ["firm20-sector1-age1", "firm42-sector3-age2"],
      "color": "orangered"
    },
    "firm15-sector1-age1": {
      "neighbors": ["firm6-sector1-age2", "firm8-sector1-age3", "firm37-sector2-age1", "firm17-sector1-age1", "firm4-sector1-age3", "firm1-sector1-age3"],
      "color": "dodgerblue"
    },
    "firm44-sector3-age2": {
      "neighbors": ["firm50-sector3-age3", "firm51-sector3-age1", "firm10-sector1-age1", "firm45-sector3-age3", "firm40-sector2-age3", "firm58-sector3-age2", "firm47-sector3-age1", "firm55-sector3-age1", "firm60-sector3-age2"],
      "color": "forestgreen"
    },
    "firm47-sector3-age1": {
      "neighbors": ["firm43-sector3-age2", "firm56-sector3-age1", "firm48-sector3-age2", "firm44-sector3-age2", "firm55-sector3-age1", "firm22-sector2-age3", "firm59-sector3-age1", "firm57-sector3-age2"],
      "color": "forestgreen"
    },
    "firm30-sector2-age3": {
      "neighbors": ["firm36-sector2-age2", "firm1-sector1-age3", "firm22-sector2-age3"],
      "color": "orangered"
    },
    "firm39-sector2-age1": {
      "neighbors": ["firm27-sector2-age2", "firm12-sector1-age2", "firm28-sector2-age3", "firm40-sector2-age3"],
      "color": "orangered"
    },
    "firm20-sector1-age1": {
      "neighbors": ["firm6-sector1-age2", "firm49-sector3-age2", "firm18-sector1-age2", "firm33-sector2-age3", "firm17-sector1-age1", "firm3-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm22-sector2-age3": {
      "neighbors": ["firm30-sector2-age3", "firm24-sector2-age2", "firm47-sector3-age1"],
      "color": "orangered"
    },
    "firm1-sector1-age3": {
      "neighbors": ["firm11-sector1-age3", "firm30-sector2-age3", "firm8-sector1-age3", "firm19-sector1-age3", "firm7-sector1-age1", "firm15-sector1-age1", "firm57-sector3-age2", "firm5-sector1-age3", "firm12-sector1-age2"],
      "color": "dodgerblue"
    },
    "firm9-sector1-age2": {
      "neighbors": ["firm14-sector1-age3", "firm11-sector1-age3", "firm6-sector1-age2", "firm8-sector1-age3", "firm4-sector1-age3", "firm17-sector1-age1", "firm3-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm43-sector3-age2": {
      "neighbors": ["firm56-sector3-age1", "firm48-sector3-age2", "firm49-sector3-age2", "firm53-sector3-age2", "firm47-sector3-age1", "firm55-sector3-age1", "firm60-sector3-age2"],
      "color": "forestgreen"
    },
    "firm26-sector2-age3": {
      "neighbors": ["firm48-sector3-age2", "firm34-sector2-age2", "firm35-sector2-age1", "firm40-sector2-age3"],
      "color": "orangered"
    },
    "firm34-sector2-age2": {
      "neighbors": ["firm26-sector2-age3", "firm18-sector1-age2"],
      "color": "orangered"
    },
    "firm6-sector1-age2": {
      "neighbors": ["firm12-sector1-age2", "firm10-sector1-age1", "firm8-sector1-age3", "firm4-sector1-age3", "firm7-sector1-age1", "firm15-sector1-age1", "firm9-sector1-age2", "firm5-sector1-age3", "firm20-sector1-age1", "firm13-sector1-age2", "firm3-sector1-age1", "firm2-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm48-sector3-age2": {
      "neighbors": ["firm43-sector3-age2", "firm50-sector3-age3", "firm26-sector2-age3", "firm56-sector3-age1", "firm41-sector3-age2", "firm47-sector3-age1", "firm58-sector3-age2", "firm60-sector3-age2"],
      "color": "forestgreen"
    },
    "firm49-sector3-age2": {
      "neighbors": ["firm43-sector3-age2", "firm50-sector3-age3", "firm51-sector3-age1", "firm45-sector3-age3", "firm53-sector3-age2", "firm41-sector3-age2", "firm55-sector3-age1", "firm20-sector1-age1"],
      "color": "forestgreen"
    },
    "firm36-sector2-age2": {
      "neighbors": ["firm24-sector2-age2", "firm30-sector2-age3", "firm14-sector1-age3", "firm25-sector2-age1", "firm38-sector2-age3"],
      "color": "orangered"
    },
    "firm4-sector1-age3": {
      "neighbors": ["firm14-sector1-age3", "firm11-sector1-age3", "firm10-sector1-age1", "firm6-sector1-age2", "firm41-sector3-age2", "firm7-sector1-age1", "firm15-sector1-age1", "firm9-sector1-age2", "firm5-sector1-age3", "firm13-sector1-age2"],
      "color": "dodgerblue"
    },
    "firm58-sector3-age2": {
      "neighbors": ["firm50-sector3-age3", "firm51-sector3-age1", "firm48-sector3-age2", "firm18-sector1-age2", "firm37-sector2-age1", "firm41-sector3-age2", "firm44-sector3-age2", "firm46-sector3-age3", "firm60-sector3-age2"],
      "color": "forestgreen"
    },
    "firm17-sector1-age1": {
      "neighbors": ["firm11-sector1-age3", "firm56-sector3-age1", "firm15-sector1-age1", "firm9-sector1-age2", "firm20-sector1-age1", "firm3-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm55-sector3-age1": {
      "neighbors": ["firm43-sector3-age2", "firm11-sector1-age3", "firm49-sector3-age2", "firm54-sector3-age2", "firm44-sector3-age2", "firm47-sector3-age1", "firm46-sector3-age3", "firm59-sector3-age1"],
      "color": "forestgreen"
    },
    "firm51-sector3-age1": {
      "neighbors": ["firm56-sector3-age1", "firm49-sector3-age2", "firm41-sector3-age2", "firm54-sector3-age2", "firm44-sector3-age2", "firm58-sector3-age2", "firm57-sector3-age2"],
      "color": "forestgreen"
    },
    "firm32-sector2-age2": {
      "neighbors": ["firm24-sector2-age2", "firm29-sector2-age2", "firm45-sector3-age3"],
      "color": "orangered"
    },
    "firm59-sector3-age1": {
      "neighbors": ["firm16-sector1-age3", "firm52-sector3-age2", "firm53-sector3-age2", "firm41-sector3-age2", "firm54-sector3-age2", "firm57-sector3-age2", "firm47-sector3-age1", "firm55-sector3-age1"],
      "color": "forestgreen"
    },
    "firm35-sector2-age1": {
      "neighbors": ["firm31-sector2-age1", "firm26-sector2-age3"],
      "color": "orangered"
    },
    "firm40-sector2-age3": {
      "neighbors": ["firm24-sector2-age2", "firm39-sector2-age1", "firm21-sector2-age3", "firm26-sector2-age3", "firm44-sector3-age2"],
      "color": "orangered"
    },
    "firm13-sector1-age2": {
      "neighbors": ["firm12-sector1-age2", "firm6-sector1-age2", "firm18-sector1-age2", "firm4-sector1-age3", "firm24-sector2-age2", "firm60-sector3-age2", "firm3-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm28-sector2-age3": {
      "neighbors": ["firm31-sector2-age1", "firm54-sector3-age2", "firm39-sector2-age1"],
      "color": "orangered"
    },
    "firm42-sector3-age2": {
      "neighbors": ["firm50-sector3-age3", "firm56-sector3-age1", "firm45-sector3-age3", "firm33-sector2-age3", "firm53-sector3-age2", "firm52-sector3-age2", "firm46-sector3-age3", "firm60-sector3-age2"],
      "color": "forestgreen"
    },
    "firm45-sector3-age3": {
      "neighbors": ["firm56-sector3-age1", "firm42-sector3-age2", "firm49-sector3-age2", "firm8-sector1-age3", "firm32-sector2-age2", "firm52-sector3-age2", "firm54-sector3-age2", "firm44-sector3-age2", "firm46-sector3-age3"],
      "color": "forestgreen"
    },
    "firm18-sector1-age2": {
      "neighbors": ["firm16-sector1-age3", "firm10-sector1-age1", "firm58-sector3-age2", "firm5-sector1-age3", "firm20-sector1-age1", "firm13-sector1-age2", "firm34-sector2-age2"],
      "color": "dodgerblue"
    },
    "firm24-sector2-age2": {
      "neighbors": ["firm50-sector3-age3", "firm13-sector1-age2", "firm36-sector2-age2", "firm32-sector2-age2", "firm40-sector2-age3", "firm22-sector2-age3"],
      "color": "orangered"
    },
    "firm41-sector3-age2": {
      "neighbors": ["firm50-sector3-age3", "firm51-sector3-age1", "firm48-sector3-age2", "firm49-sector3-age2", "firm4-sector1-age3", "firm52-sector3-age2", "firm58-sector3-age2", "firm59-sector3-age1"],
      "color": "forestgreen"
    },
    "firm54-sector3-age2": {
      "neighbors": ["firm51-sector3-age1", "firm28-sector2-age3", "firm45-sector3-age3", "firm53-sector3-age2", "firm55-sector3-age1", "firm46-sector3-age3", "firm60-sector3-age2", "firm59-sector3-age1"],
      "color": "forestgreen"
    },
    "firm57-sector3-age2": {
      "neighbors": ["firm51-sector3-age1", "firm1-sector1-age3", "firm53-sector3-age2", "firm52-sector3-age2", "firm47-sector3-age1", "firm46-sector3-age3", "firm60-sector3-age2", "firm59-sector3-age1"],
      "color": "forestgreen"
    },
    "firm5-sector1-age3": {
      "neighbors": ["firm16-sector1-age3", "firm10-sector1-age1", "firm6-sector1-age2", "firm1-sector1-age3", "firm19-sector1-age3", "firm18-sector1-age2", "firm4-sector1-age3", "firm7-sector1-age1", "firm3-sector1-age1", "firm2-sector1-age1"],
      "color": "dodgerblue"
    },
    "firm27-sector2-age2": {
      "neighbors": ["firm31-sector2-age1", "firm39-sector2-age1"],
      "color": "orangered"
    },
    "firm2-sector1-age1": {
      "neighbors": ["firm5-sector1-age3", "firm6-sector1-age2"],
      "color": "dodgerblue"
    },
    "firm3-sector1-age1": {
      "neighbors": ["firm16-sector1-age3", "firm14-sector1-age3", "firm6-sector1-age2", "firm8-sector1-age3", "firm17-sector1-age1", "firm9-sector1-age2", "firm5-sector1-age3", "firm20-sector1-age1", "firm13-sector1-age2"],
      "color": "dodgerblue"
    }
  },

  "firm_default": {
    "hireProb": 0.9,
    "fireProb": 0.05,
    "isHiring": true,
    "workers": [{"num": 10, "employed": true}]
  },

  "worker_default": {
    "searchingProb": 1,
    "employed": true
  }
}
```

Giving rise to the following network
 
![example](img/example1.png)

[JSON]: json.org