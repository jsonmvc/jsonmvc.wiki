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
```

Rules:
* patches will be determined by the captured event and the conditional
* if more patches are queued the order in which they are specified in the element will be the order in which the patches will be applied
* evaluation of the expression happens at the moment the patch is queued

Steps:
1. an event is captured and the first bubble up element with a patch is reached
2. patches are selected if the type of event exist in the list of listeners
3. patches are filtered based on the conditional result
4. if patches have operations with dynamic paths these are evaluated - the default behavior of patches should be respected e.g. if any operation fails the patch fails.
5. if patches have operations with expressions values these are evaluated

*NOTE*: In order to speed up the patch parsing, patches are parsed at compile time and at render they are queued in preparation for a trigger. Only the expression is evaluated at trigger time IF its a dynamic value - otherwise this can be skipped. Also, conditions can be prepared in advanced so that a verification of which patches have conditions is made at compile time rather than run time.

*NOTE*: In order to speed up the patching, generate code for the specific computations (e.g. processing dynamic paths or expressions) without function calls. This increases the application bundle a bit but makes debugging much easier as the stack trace is reduced and also provides better performance as no new encapsulation is needed.

*NOTE*: Before applying patches, if the `path` is used inside the element (e.g. self feeding) then there is an opportunity for an eager computation and feed the change straight to the view before it reaches the datastore. This way things can be instantaneously but also reevaluated after the store has finalized applying the patch.

*NOTE*: **Opportunity**! The patch apply method and process can be determined at compile time so as to avoid a very expensive tree search of the given path. ALSO! because datastore listeners are known at compile time, the intense process of figuring out which listener will be triggered when something changes will be minimal!
The end result will be more verbose but simpler code which is easier to debug and optimize! A very similar process to what `Svelte` is trying to achieve.

*NOTE* Variable names like `attr` or `isVisible` will not be able to be used by the user when specifying the ui paths

*NOTE*: ** Language subset ** move to models/controllers page. Expressions and functions can be written in a subset of a C syntax language - in this current development path JS is used but I see no reason why the AST can't be compiled to other languages as well making the environment in which the application runs irrelevant. Also this also brings up the opportunity to provide a canvas rendering or even a wasm compilation.

#### Locally available variables:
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
