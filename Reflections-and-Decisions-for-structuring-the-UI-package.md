## Syntax

#### Example 1 - The simplest view possible
```
div Text
```

#### Example 2 - Add a class name

*NOTE*: If the element is not specified, it will be created as a `div` by default.  

```
.foo 123
```

#### Example 3 - Access the data-store and use the value
```
name: /item/name
---
.foo The item name is {{ name }}
```

#### Example 4 - Process values inside the template
```
date: /item/createdAt
---
.foo The date is {{ format.YYYYMMDD(date) }}
```

#### Example 5 - Create or remove an element based on a condition
```
name: /item/name
type: /item/type
---
.foo(
  if type === "ok"
) The item name is {{ name }}

```

#### Example 6 - forEach loop
```
items: /items/list
---
div(
  forEach items
)
  div item value is {{ forEach.value }}
  div item key is {{ forEach.key }}
  div item index is {{ forEach.index }}
  div all items can still be accessed with {{ forEach.list }}
```

#### Example 7 - Nested forEach loop
```
items: /items/list
---
div(
  forEach items
)
  div Example with nested loops for {{ forEach.value.name }}
  div(
    forEach forEach.value.subItems
  )
    div subItem value is {{ forEach.value }}
    div subItem key is {{ forEach.key }}
    div subItem index is {{ forEach.index }}
    div parent value is {{ forEach.outer.value }}
    div parent key is {{ forEach.outer.key }}
    div parent index is {{ forEach.outer.index }}
```

#### Example 8 - Data access can be declared also inside the view
```
div(
  forEach get("/items/list")
) The name of the item is {{ get(`/names/${forEach.key}`) }}
```

#### Example 9 - Select an item from a list
```
items: /items/list
id: /items/selectedId
name: `/items/list/${id}/name`
---
.flex
  button(
    forEach items
    on:click add /items/selectedId forEach.value.id
  ) {{ forEach.value.name }}

div(
  if isNotEmpty(id)
) The item name is {{ name }}
```

#### Example 10 - Nested data definition
```
id: /items/selectedId
itemData: `/items/list/${id}`
item:
  name: itemData.name
  date: format.YYYYMMDD(itemData.date)
  isReady: isNotEmpty(item.name) && isNotEmpty(item.date)
---
.foo(
  if item.isReady
) The item name is {{ item.name }} and was created on {{ item.date }}
```
*NOTE*: You don't need to do extra verifications like `item && item.name` in order to avoid errors. The framework handles these gracefully.

#### Example 11 - Locally defined variables
```
id: /items/selectedId
list: /items/list
---
.foo(
  if list[id]
  vars:
    name: list[id].name
    day: format.DD(list[id].date)
    other: list[id].other
    things:
      one: vars.other[0].name
      two: vars.other[1].name
      
) The item {{ vars.name }} and was created on {{ vars.day }} with {{ vars.things.one }} and {{ vars.things.two }}
```
*NOTE*: As before, all access checking is done by the framework and on errors the value will just not be included and will not affect the anything else.

#### Example 12 - Attributes
```
emailValue: /user/email
---
input(
  attr:name "email"
  attr:type "text"
  attr:value emailValue
  on:blur add /user/email attr.value
)
```

#### Example 13 - Styles
```
div(
  style:backgroundColor "red"
  style:
    color: "green"
    fontSize: "13px"
) Test
```

#### Example 14 - Styles
```
div(
  style:backgroundColor "red"
  style:
    color: "green"
    fontSize: "13px"
) Test
```

#### Example 15 - One line
```
div.foo.bar.bam#baz[name="person"][data-id=`person-${id}-${attr.name}`] My name is {{ name }} born on {{ formatYYYYMMDD(birthDate) }}
```

The same thing but in extended format:
```
name: /person/name
---
div(
  attr:name "person"
  attr:data-id `person-${id}-${attr.name}`
  .foo
  .bar.bam
  #baz
) My name is {{ name }} born on {{ formatYYYYMMDD(birthDate) }}
```

---
Variable names and same category (attr, classes, etc) are ordered by word length - usually shorter names tend to be more generic ` name ` vs ` personName ` which would also mean that these might be used in the longer names in path expressions.

With complex paths:
```
id: /collections/selectedId
item: `/collections/items/${id}`
categoryId: /categories/active
---
div(
  for (key, value) in items
  if value.category ===  
)
```

## Declarations and precedence

1) **forEach**

Determines if the element is rendered or not a) the array can be empty and no elements will need creating b) there is at least one element which makes the instantiation happen

- ` forEach items `
- ` forEach [item1, item2, item3]

Then use as ` forEach.value `, ` forEach.key `,  ` forEach.index `, ` forEach.array `, ` forEach.length `

Extened as array:
```
forEach:
- item1
- item2
- item3
```

Extended as object:
```
forEach:
  firstItem: item1
  otherItem: item2
```

2) **if**

Decides if the element will exist - it won't be included in the DOM until the result is ` true `.
Only the end values are considered.

- ` if value === "123" `
- ` if isValid(value) `
- ` if isValid(value) && isVisible `

Extended as array:
```
if:
- isValid(value)
- isVisible
- || type === "ok" && list.length > 0
```
Can be used later as ` if[0] `, ` if[1] `, ` if[2] `

Extended as object:
```
if:
  theContentIsAvailable: isValid(value)
  element:
    isVisible: isVisible
    isCompatible: || type === "ok" && list.length > 0
```
Can be used later as ` if.theContentIsAvailable `, ` if.element.isVisible `

3) **vars**
Allows the creation of locally scoped (and available to children) variables through the use of ` vars.item ` or ` vars.item.name `

- ` vars:sampleText "foo" `
- ` vars:date formatYYYYMMDD(item.date) `

Extended as array:
```
vars:
- "foo"
- format.YYYYMMDD(item.date)
- fooBar.realName
```

And use later as ` vars[0] `,  ` vars[1] `,  ` vars[2] `

Extended as object:
```
vars:
  sampleText: "foo"
  date: formatYYYYMMDD(item.date)
  item:
    name: fooBar.realName
    date: formatYYYYMMDD(item.date)
```

4) **attr**
- ` attr:name "foo"
- ` attr:type "text" `
- ` attr:name value `
- ` attr:name toLowerCase(name) ` 

Adds structural aspects to the element.

*NOTE*: Lacks array form

Extended as object:
```
attr:
  name: "foo"
  type: toLowerCase(type)
```

5) **style**
Adds interface aspects to the element that give meaning in the form of graphics on the user interface and as a first step in user experience that will consist of actions and animations

Provides the values that can be used further in the processing/prettifying part of the element

- ` style:background "red" `
- ` style:color attr.color `

*NOTE*: Lacks array form

Extended as object:
```
style:
  backgroundColor: "red"
  color: "blue"
```
Can be used later as ` style.color `, ` style.backgroundColor `

6) ** class ** 
- ` class foo `
- ` class foo bar `
- `` .`color-${id}` `` 

7) ** id ** (identification)
- ` id "uniqueName"`
- `` id `item-${id}` ``
```
id
- category
- type
- id
```
```
id
  name "sampleName"
  id item.id
```
This provides a way to provide an unique or definitive way to reference or access this element. A schema can be put in place e.g. ` elementType `, ` actionType `,  ` variant `, so that to provide both context and identification. This may or may not be the ` id ` that ends up in the DOM.

8). Triggers and Patches
```
on:click
- add /foo "bar"
```
or
```
on:blur
- add `/foo/${id} formatMoney(barValue + attr.value) // this way the value can be processed right before sending the patch thus reducing some logic from the receiving end
- remove /bam
- add /foo/saveDate get("/time/ms")
- add /baz get(attr.aPathDefinedEarlier)
```

9) Animations:
```
animate
- fadeIn ? isShowing 
- slideUp ? isHiding
```
or
```
animate
- translateX 10 ? nextAnimationStarted @ 200 // this will add a 200ms delay
- translateY 10 ? nextAnimation
```
There are many actions that can be configured by animations - similar to the patch syntax where several placeholders can be defined (e.g. op, path, value) here this can be (transitionName, argument(s))


10). testing/validation - how things should be orchestrated maybe the testing phase can be by-passed a bit and a more declarative approach is possible

Access to any location can be be made at every location - not just top down - an attribute might require a css class if it's set or an action require an attribute. The only thing to ensure is that a loop cannot be made between two locations.

Any of the above have the following extensions:

1) **?** - conditional execution:
```
style:background "red" ? isNotValid

// Conditional execution can be added even on existence conditions
if isValid ? IN_DEV
```
2) **|** - debugging and analysis tools  
```
for item in items | debugger

// Event on patches
on:click 
- add /foo 123 | stepper
- remove /bar 

// Even on conditionals
.bg-yellow ? isPending | recorder
```

3) **@** - delay execution
```
animate
- fadeIn easeInOut ? isCreated @ 200 // will apply the animation after 200 ms
if isValid @ 200 + attr.value
```
## Identification (or tagging)

There should be a mechanism for tagging/labeling/id-ing elements for further referencing.

This tagging will be used in:
* animations
* testing
* forms
* controllers

Specification:
* Each tag should be unique for the current view.
* Should this be transparent to the final html? If so maybe through a [data-element-tag]

The id can be a) relative b) scoped or c) unique. The unique id is easy to generate automatically but very hard to define by a developer and keep track of.

It should follow a certain pattern of specificity - e.g. element type, function and context.

For example iterating over a collection will produce an id of the element.

## Datasets

Instead of using the [attribute] syntax maybe a simpler `data` one is more beneficial to properly specify the intent.

```
div(
  data:id 123
)
```

This will produce `<div data-id="123"></div>`

## Attributes

Examples
```
// same as a css selector would (but without the modifiers)
div[name="foo"]

// using the namespace
div(
  attr:name "foo"
)
```

## Expressions

Assignation is not allowed anywhere in expressions. This can cause serious issues for rendering.

Example:
```
title: /article/title
---
div Text is {{ (title = 23) }}
```
This will be flagged during development (with a console error or a debugger) and ignored during production.

## Elements

Elements are composed from a header and body

```
div Text
```
The element header is `div` and the element body is `Text`

```
div(
  .bar
) Text
```
The header is still div.bar and the body is still `Text`

The header has two parts, a short version:
```
.foo.bar.baz#foo[name="bar"] Bam
```
Which will create the element `<div class="foo bar baz" id="foo" name="bar">Bam</div>`

Or an expanded version:
```
.foo(
  .bar
  .baz
  #foo
  attr:name "bar"
) Bam
```
Which produces the same result.

The short version can declare only the following:
* Classes: simple `.foo` or dynamic `` .`foo-${itemId}` ``
* IDs: simple `#foo` or dynamic `` #`foo-${itemId}` ``
* Attributes: simple `[data-id="foo"]` or dynamic `` [data-id=itemId] ``

The extended version has more declarations and more capabilities e.g. conditionals or comments

## Variables

There are two types of variables: state variables and partial models.

### State Variables
These are declared in the view header and are available globally in the view.

Ways to declare state variables:

1. As a path:
```
foo: /foo
list: /articles/filtered/list
```

2. As an expression:
```
// Static value
dateFormat: "YYYY-MM-DD"

// Evaluated at run time after the `title` value is retrieved from the state
titleTrimed: trim(23, title)

// Can rely on the value produced by other expressions
titleReadyForUI: titleTrimed + '...'

// For dynamic paths expressions can be used with the `get` global
id: /articles/selectedId
title: get(`/articles/list/${id}/title`)
```
*NOTE*: The `get` call will ensure that when the value changes in the datastore the value will be updated in the view as well - for views, the get function works also as a sync.

3. As a map of the above
```
id: /articles/selectedId
dateFormat: "YYYY-MM-DD"
article:
  title: get(`/articles/list/${id}/title`)
  summary: trim(23, get(`/articles/list/${id}/summary`))
  dates:
    createdAt: date(dateFormat, get(`/articles/list/${id}/createdAt`)
    updatedAt: date(dateFormat, get(`/articles/list/${id}/updatedAt`)
```
*NOTE*: If an expression can't be evaluated or a path doesn't exist, the `article` object will still be created with the remaining values.

*FUN FACT* Expressions are actually a short hand for models that instead of outputting the value to the state they keep the computation at the local level. They are `scoped and temporary models`.

### Usage

As much as possible the template system uses expressions to provide the most concise and intuitive way to use variables.

The only place where variables need the template brackets is in the element body:
```
div Text {{ value }} content
```

Instead of using directives with pipes (e.g. like in angular or other systems), some functions are provided at run time inside expressions:
```
div Text {{ date("YYYY-MM-DD", value) }}
```
These are always provided in their curried version so that they are easily reusable.

These global functions are declared and processed at compile time:
```
globals: {
   date: (format, value) => formattedValue
}
```
And a cached version & synced with data at run time. So in the event that they are called inside an element that is re-rendered but the variables on which it depends do not change, the computation will not be called again.

Some functions will come pre-bundled in the framework, but more can be added easily.

Predefined functions:
---
1) **get** (path: string) => any

2) ` format ` - **formatYYYYMMDD** (date:any) => string // and many more formats as simple function names ` formathhMM ` or simpler ` formatDD ` (gets only the day), or ` formatEuro ` for currency with symbol, ` formatMoney `, ` formatInch `, ` formatInt `, ` formatFloat `

3) ` to ` - **toLowerCase** (value:string|number) => string // add many more string manipulation functions, e.g ` round(value, 3) `

4) **stringify** (value:object) => string // add object manipulation functions e.g. ` sum(values(object)) `

5) ` env ` - **envIsConnected** => boolean // add run-time environment statuses (network, storage, permissions, etc)

6) **APP_TITLE** => text // add environment variables directly as is with uppercase letters - that's the only condition and which methods are not allowed to start with a capital letter - this way no more ` process.env.VAR ` access, ` IN_DEV `, ` IN_PROD `, ` IN_TEST `

7) ` is ` - **isAnimating** => boolean // gives information about the element and the state in which it is, ` isValid `, ` isDirty `, ` isNotValid `, ` isAlone `, ` isFirst `, ` isLast ` // gives information about the context in which the element exists - this can be used in order to make the element behave differently when it is the only one in a ` for ` loop

8) ` has ` - ** hasChildren **, ` hasSiblings `, ` hasText `

9) ` next ` - ** next.hasStartedAnimation **, ` next.isValid `, ` next.attr.name ` is used to get information about the next element

10) ` prev ` - ** prev.hasFinishedAnimation `, ` prev.hasChildren `, ` prev.isValid `, ` prev.style.background `

11) ` parent ` - ** parent.isLoading **

Overwriting will not be possible and things like `date` will be considered `reserved` by the platform. This can throw developers off so it must be carefully explained so that unnecessary forking/PRs and time/effort from those developers be spared.

The assumption that the framework makes is that it consistency and reliability trump eager customization. So instead of customization, extending the framework is preferred.

## CSS Classes

Structure
```
[.][className] [? conditional]
```

Examples:
```
.foo
.`${item}-foo`
.foo ? isVisible
```

## ID

Structure
```
#[idname] [? conditional]
```

Examples:
```
#foo
#`${itemId}-foo`
#foo ? isVisible
```

## Animations

Animations need to be a first class citizen in the framework space. They are needed and desired and very hard to accomplish in other frameworks. The orchestration, computation, identification and specification should exist in the same syntax space for a simplified mental model.

What is the most intuitive way to think about transitions? Let's break animation down:
* Triggers
* Registration
* Life-cycle
* Chaining / Timing
* Transitions

The declarative approach of the framework will allow for interesting things - like precalculations at compile time and generation of optimized code that does animation scoped to the local view.

```
from: vuejs
enter-class
enter-active-class
enter-to-class
leave-class
leave-active-class
leave-to-class
```

Types of animation
```
Easing
Offset & Delay
Parenting
Transformation
Value change
Masking

https://cdn-images-1.medium.com/max/800/1*u7FTwsfdRf_tuSzYS0MKzw.gif
```

Considerations for determining the animation syntax:
* The animation engine uses a multi-element/tree representation - one element animations should be a specific case.
* Animations cannot happen without elements existing - existance is determined by conditionals (which are state values) and nesting (when an element depends on another element to exist).
* The animation engine should be in a continuum - e.g. not activated one an event occurs, but a permanent actor in the ui thread that somethings becomes idle.
* Identification - elements that will be used in animations need a way to be identified both directly (tagged) and indirectly (children of a tagged element).
* Triggers are state bound - an animation cannot start unless that triggering is added to the state. Eager execution will be possible until the patch is being processed by the state - but the patching system will determine if this can be handled eagerly.
* Inspiration 
  ** The Flutter engine (at least about the definition/syntax part)
  ** FLIP https://aerotwist.com/blog/flip-your-animations/

#### SIMPLE VERSION

Maybe a simple version can be provided after all focused only on element lifecycle through the use of conditionals and classes:
```
div(
  .fade-in ? isShowing
  .fade-out ? isHiding
  .bounce ? isVisible
) Text

input(
  .bg-yellow.slow ? isEditing
  .bg-red.slow ? isInvalid && isTouched
  .bg-green.fast ? isValid
)
```

The CSS can also be processed, made into an AST and then animation can be properly computed:
https://github.com/csstree/csstree

## Conditionals

A few conditionals can most of the hooks that a developer might be interested when doing simple things:

#### Elements
* `isVisible` - the element becomes visible on the page
* `isCreated` - the element was just appened to the dom - after how long does this make

#### Form elements
* `isInvalid` 
* `isValid`
* `isTouched`
* `isDirty`
* `isPristine`

For forms these can also be called as functions
```
input(
  tag "emailInput"
  .border-red ? isInvalid && isDirty
)
.bg-red(
  if isInvalid("emailInput") && isDirty("emailInput")
) There is an error!
```










## Patch and changes to the state
Structure:

```
[on:trigger(s)] [? conditional]
- [operation] [path] [expression] [? conditional]`
- ... more operations can be chained under the same trigger
```

Examples:
```
on:click ? isVisible
- add /foo 123
- add /bam itemValue * 10 // with expression `itemValue * 10` that will be evaluated
- remove /bar ? barValue > 10

on:blur
- remove `/foo/${id}` // with a path as an expression
- remove bar // if the path does not start with a slash then an expression is used e.g. bar is a variable

on:keyup:blur // triggers can be concatenated
- add /foo attr.value

on:click | debugger // this will give a stepped debugger OR a place a debugger at the end of the patch evaluation before it is sent to the data store (a stepped debugger is nicer)
- add /foo attr.value
```

Rules:
* patches will be determined by the captured event and the conditional
* if more patches are queued the order in which they are specified in the element will be the order in which the patches will be applied
* evaluation of the expression happens at the moment the patch is queued

Steps:
1. an event is captured and the first bubble up element with a patch is reached
2. patches are selected if the type of event exist in the list of listeners
3. patches are filtered based on the conditional result
4. if patches have operations with dynamic paths these are now evaluated - the default behavior of patches should be respected e.g. if any operation fails, the patch fails.
5. if patches have operations with expression values, these are now evaluated
6. [optional] if the op paths are used in the UI then a quick update can occur at this step
7. the patches are applied on the datastore and the process ends

*NOTE*: In order to speed up the patch parsing, patches are parsed at compile time and at render they are queued in preparation for a trigger. Only the expression is evaluated at trigger time IF its a dynamic value - otherwise this can be skipped. Also, conditions can be prepared in advanced so that a verification of which patches have conditions is made at compile time rather than run time.

*NOTE*: In order to speed up the patching, generate code for the specific computations (e.g. processing dynamic paths or expressions) without function calls. This increases the application bundle a bit but makes debugging much easier as the stack trace is reduced and also provides better performance as no new encapsulation is needed.

*NOTE*: Before applying patches, if the `path` is used inside the element (e.g. self feeding) then there is an opportunity for an eager computation and feed the change straight to the view before it reaches the datastore. This way things can be instantaneously but also reevaluated after the store has finalized applying the patch.

*NOTE*: **Opportunity**! The patch apply method and process can be determined at compile time so as to avoid a very expensive tree search of the given path. ALSO! because datastore listeners are known at compile time, the intense process of figuring out which listener will be triggered when something changes will be minimal!
The end result will be more verbose but simpler code which is easier to debug and optimize! A very similar process to what `Svelte` is trying to achieve.

*NOTE* Variable names like `attr` or `isVisible` will not be able to be used by the user when specifying the ui paths

*NOTE*: ** Language subset ** move to models/controllers page. Expressions and functions can be written in a subset of a C syntax language - in this current development path JS is used but I see no reason why the AST can't be compiled to other languages as well making the environment in which the application runs irrelevant. Also this also brings up the opportunity to provide a canvas rendering or even a wasm compilation.

#### Patching system

## Locally available variables:
* `attr`: Gives access to all the properties the element has.
* `isVisible`: true if the element is visible on the page. This is evaluated as required, e.g. if this is the conditional on a patch then it will be evaluated after the expression is evaluated and before adding the patch to the queue

.db
  .f1.b Sample form
  div#email-field.f4(
    [name] "foobar"
    [customAttr] "bla " + name ? isAuth
    // something needs to be said about the following line
    .red ? !isValid
    .`item-${index}`
    on:click:tap
    - add /foo/bar 123 ? isValid
    on:blur
    - add /foo/bar "test"
    if isValid
    for (value, key, index) in errors
    html contentVariable
  ) The award goes
    | to multiline content
    | named {{ fullName }}

  button(
    patch:blur add /foo/bar 123
    if isValid
    for (item, key, index) in errors
    for (item, key) in errors
    for item in errors
    content:html fooBar
  )

  button(
    if isSubmit
    name="foo"
    patch add /form/submit true
  ) Submit email

  /* Commenting
  // Comment
  -- fullName = name + surname
  .db(
    bla="bla" ? isFoo
    .red ? isValid
    .bar
    if isSubmit ? isFoobar
    patch add /foo 123 ? isbamboo
    html contentVariable ? isFloop
  )
    .db(
      for error in errors
    ) {{ error }}
```




  ---
  Track mutation at the database end:
  If there is an object that is iterated on then use that iteration to finger-print each item
  e.g. use their key to identify them then and link the element reference to the database
  reference - if a patch modifies that location that is currently in the dom then update
  directly the element in question - avoiding the entire reprocessing of the view / going
  through complex calculations based on the parent object.
  There is never the need to :key or add an ID to an element - everything is happening
  automatically.
  Arrays however expose a problem if they are overwritten while preserving the same elements with a few additions at the tail.
  In order to circumvent a logistical issue with introducing the responsibility of
  tagging at the ui end - this is a problem that needs to be addressed at the data end.
  Array items should be responsible for making themselves unique - e.g. via an _unique field
  similar to MongoDB approach.
  For an out-of-the-box solution, arrays can be indexed automatically based on:
  a) the position of the item in the array
  b) the content of the item
  thus generating a hash that will be then used when the array is changed entirely
  _unique_key = hash(pos, content)
  However if the position is changed, the hash can still be made and figure out what has changed trying to
  find the previous identical items.
*/

/*
  Directive
  ---
  [name](:[modifier])?\s[body](\?[conditional])?

  Class
  ---
  .foo
  .item-{{ index }}-name // .item-1-name
  .red ? !isValid

  A comment can also be a directive - it does not influence the end code but it
  influences debugging

  Debugger
  ---
  div(
    debugger
    for item in items
  )

  This will render everything until this element and then let the user inspect the variables available
  at this location.

  Attributes
  ---
  div(
    #foo
    .dib
    [name] isFooBar + "bla"
    [data-id] `item-${index}`
  )

  [name]=[code]
  After the equal sign can follow a string name="foo" or simply a variable that
  will be converted to string name=fooName or code that can be executed as an expression
  name=count > 1 ? 'many' : 'one'

  @TODO: Include http://jsep.from.so/ for parsing JS expressions!

  attr="foo"
  attr=userName
  attr=`name-${userName}`
  attr="name-" + userName
  attr=isValid ? 'ok' : 'not-ok'
  attr="name" ? isValid

  Patches
  ---
  patch OP PATH JSExpression

  patch merge /foo { foo: 123 }

  patch add /foo valid + 123
  -> This has several conditions:
  - if it looks like a number then it is converted to a number
  - if it looks like a string then it is convert to string
  - if there is a schema at that location then coerce the value to that schema value

  Automatic detection for nested access:
  obj.name.prop[foo]

  This expands to obj && obj.name && obj.name.prop && obj.name.prop[foo] in order to avoid "cannot read X of undefined"
  Or better yet this is replaced with a variable so that this access description happen at compile time
  so that you basically end up with:
  __var123__

  and at the top of the file you get:
  __var123__: initialLocation/name/prop/foo

  there are a few problems with this approach:
  - if there are dynamic properties
  - if its inside an interation

  actually, instead of keeping the file structure with the values on top and have the thing recompile when something
  changes, we need to precompile static vs dynamic content and put listeners at the dynamic end so that if

  div(v-if="something") {{ showFoo }}

  then showFoo is not listened to until `something` is true and only as long as `something` is true.

let template1 = `
name: /user/name
surname: /user/surname
isAuth: /user/isAuth
---
.db
  .f1.b Sample form
  -- fullName = name + surname
  div#email-field.f4(
    name="foobar"
    customAttr="bla " + name ? isAuth
    // something needs to be said about the following line
    .red ? !isValid
    .item-{{ index }}
    patch add /foo/bar 123 ? isValid
    patch:blur add /foo/bar "{{ name }}"
    if isValid
    for (value, key, index) in errors
    html contentVariable
  ) The award goes
    | to multiline content
    | named {{ fullName }}

  button(
    patch:blur add /foo/bar 123
    if isValid
    for (item, key, index) in errors
    for (item, key) in errors
    for item in errors
    content:html fooBar
  )

  button(
    if isSubmit
    name="foo"
    patch add /form/submit true
  ) Submit email

  /* Commenting
  // Comment
  -- fullName = name + surname
  .db(
    bla="bla" ? isFoo
    .red ? isValid
    .bar
    if isSubmit ? isFoobar
    patch add /foo 123 ? isbamboo
    html contentVariable ? isFloop
  )
    .db(
      for error in errors
    ) {{ error }}
`;

let template2 = `
div[add /foo/bar "{{ bar }}"] Doo dap
`;

let dom = new Dom();

template1;

let result = dom.compile(template2);
console.log(result);

## Other ideas
* If computation/calculation happens in a web worker then debugging might be even more interesting as the ui thread is frozen but the workers as not - explore this idea space.
* Pre-calculation and generation of specific code can be incrementally added - e.g. until the generation engine for a specific functionality is ready, a function is invoked. When the engine can then precompute it will just replace the function call with optimized code.
* New versions of the framework should only address performance and security aspects. In order words, the application/code never needs to change - what you write now is final - just the engine gets better and better.
```