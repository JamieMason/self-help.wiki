Here is the RxJS [Operator Decision Tree](https://rxjs.dev/operator-decision-tree) modelled using [JamieMason/self-help](https://github.com/JamieMason/self-help).

At the time of writing, GitHub's styling for nested [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details) Elements suits this use case poorly, but you can feed Markdown into _anything_ (notably [Gatsby](https://www.gatsbyjs.org/) or [Jekyll](https://jekyllrb.com/)) and create something useful which looks nice as well. Hopefully GitHub's styling can be improved and these kinds of Interactive Guides might become more common in project READMEs.

***

<ul><ul><li><details><summary>I have one existing Observable, and</summary><ul><ul><li><details><summary>I want to change each emitted value</summary><ul><ul><li><details><summary>to be a constant value</summary><ul><ul>

https://rxjs.dev/api/operators/mapTo

</ul></ul></details></li><li><details><summary>to be a value calculated through a formula</summary><ul><ul>

https://rxjs.dev/api/operators/map

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to pick a property off each emitted value</summary><ul><ul>

https://rxjs.dev/api/operators/pluck

</ul></ul></details></li><li><details><summary>I want to spy the values being emitted without affecting them</summary><ul><ul>

https://rxjs.dev/api/operators/tap

</ul></ul></details></li><li><details><summary>I want to allow some values to pass</summary><ul><ul><li><details><summary>based on custom logic</summary><ul><ul>

https://rxjs.dev/api/operators/filter

</ul></ul></details></li><li><details><summary>if they are at the start of the Observable</summary><ul><ul><li><details><summary>and only the first value</summary><ul><ul>

https://rxjs.dev/api/operators/first

</ul></ul></details></li><li><details><summary>based on a given amount</summary><ul><ul>

https://rxjs.dev/api/operators/take

</ul></ul></details></li><li><details><summary>based on custom logic</summary><ul><ul>

https://rxjs.dev/api/operators/takeWhile

</ul></ul></details></li></ul></ul></details></li><li><details><summary>if they are exactly the n-th emission</summary><ul><ul>

https://rxjs.dev/api/operators/elementAt

</ul></ul></details></li><li><details><summary>if they are at the end of the Observable</summary><ul><ul><li><details><summary>and only the last value</summary><ul><ul>

https://rxjs.dev/api/operators/last

</ul></ul></details></li><li><details><summary>based on a given amount</summary><ul><ul>

https://rxjs.dev/api/operators/takeLast

</ul></ul></details></li></ul></ul></details></li><li><details><summary>until another Observable emits a value</summary><ul><ul>

https://rxjs.dev/api/operators/takeUntil

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to ignore values</summary><ul><ul><li><details><summary>altogether</summary><ul><ul>

https://rxjs.dev/api/operators/ignoreElements

</ul></ul></details></li><li><details><summary>from the start of the Observable</summary><ul><ul><li><details><summary>based on a given amount</summary><ul><ul>

https://rxjs.dev/api/operators/skip

</ul></ul></details></li><li><details><summary>based on custom logic</summary><ul><ul>

https://rxjs.dev/api/operators/skipWhile

</ul></ul></details></li></ul></ul></details></li><li><details><summary>from the end of the Observable</summary><ul><ul>

https://rxjs.dev/api/operators/skipLast

</ul></ul></details></li><li><details><summary>until another Observable emits a value</summary><ul><ul>

https://rxjs.dev/api/operators/skipUntil

</ul></ul></details></li><li><details><summary>that match some previous value</summary><ul><ul><li><details><summary>according to value equality</summary><ul><ul><li><details><summary>emitted just before the current value</summary><ul><ul>

https://rxjs.dev/api/operators/distinctUntilChanged

</ul></ul></details></li><li><details><summary>emitted some time in the past</summary><ul><ul>

https://rxjs.dev/api/operators/distinct

</ul></ul></details></li></ul></ul></details></li><li><details><summary>according to a key or object property</summary><ul><ul><li><details><summary>emitted just before the current value</summary><ul><ul>

https://rxjs.dev/api/operators/distinctUntilKeyChanged

</ul></ul></details></li></ul></ul></details></li></ul></ul></details></li><li><details><summary>that occur too frequently</summary><ul><ul><li><details><summary>by emitting the first value in each time window</summary><ul><ul><li><details><summary>where time windows are determined by another Observable's emissions</summary><ul><ul>

https://rxjs.dev/api/operators/throttle

</ul></ul></details></li><li><details><summary>where time windows are determined by a time duration</summary><ul><ul>

https://rxjs.dev/api/operators/throttleTime

</ul></ul></details></li></ul></ul></details></li><li><details><summary>by emitting the last value in each time window</summary><ul><ul><li><details><summary>where time windows are determined by another Observable's emissions</summary><ul><ul>

https://rxjs.dev/api/operators/audit

</ul></ul></details></li><li><details><summary>where time windows are determined by a time duration</summary><ul><ul>

https://rxjs.dev/api/operators/auditTime

</ul></ul></details></li></ul></ul></details></li><li><details><summary>by emitting the last value as soon as enough silence has occured</summary><ul><ul><li><details><summary>where the silence duration threshold is determined by another Observable</summary><ul><ul>

https://rxjs.dev/api/operators/debounce

</ul></ul></details></li><li><details><summary>where the silence duration threshold is determined by a time duration</summary><ul><ul>

https://rxjs.dev/api/operators/debounceTime

</ul></ul></details></li></ul></ul></details></li></ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to compute a formula using all values emitted</summary><ul><ul><li><details><summary>and only output the final computed value</summary><ul><ul>

https://rxjs.dev/api/operators/reduce

</ul></ul></details></li><li><details><summary>and output the computed values when the source emits a value</summary><ul><ul>

https://rxjs.dev/api/operators/scan

</ul></ul></details></li><li><details><summary>and output the computed values as a nested Observable when the source emits a value</summary><ul><ul>

https://rxjs.dev/api/operators/mergeScan

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to wrap its messages with metadata</summary><ul><ul><li><details><summary>that describes each notification (next, error, or complete)</summary><ul><ul>

https://rxjs.dev/api/operators/materialize

</ul></ul></details></li><li><details><summary>that includes the time past since the last emitted value</summary><ul><ul>

https://rxjs.dev/api/operators/timeInterval

</ul></ul></details></li></ul></ul></details></li><li><details><summary>after a period of inactivity</summary><ul><ul><li><details><summary>I want to throw an error</summary><ul><ul>

https://rxjs.dev/api/operators/timeout

</ul></ul></details></li><li><details><summary>I want to switch to another Observable</summary><ul><ul>

https://rxjs.dev/api/operators/timeoutWith

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to ensure there is only one value</summary><ul><ul>

https://rxjs.dev/api/operators/single

</ul></ul></details></li><li><details><summary>I want to know how many values it emits</summary><ul><ul>

https://rxjs.dev/api/operators/count

</ul></ul></details></li><li><details><summary>I want to prepend one value</summary><ul><ul>

https://rxjs.dev/api/operators/startWith

</ul></ul></details></li><li><details><summary>I want to delay the emissions</summary><ul><ul><li><details><summary>based on a given amount of time</summary><ul><ul>

https://rxjs.dev/api/operators/delay

</ul></ul></details></li><li><details><summary>based on the emissions of another Observable</summary><ul><ul>

https://rxjs.dev/api/operators/delayWhen

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to group the values</summary><ul><ul><li><details><summary>until the Observable completes</summary><ul><ul><li><details><summary>and convert to an array</summary><ul><ul>

https://rxjs.dev/api/operators/toArray

</ul></ul></details></li><li><details><summary>and convert to a Promise</summary><ul><ul>

https://rxjs.dev/api/operators/Observable

</ul></ul></details></li></ul></ul></details></li><li><details><summary>consecutively in pairs, as arrays</summary><ul><ul>

https://rxjs.dev/api/operators/pairwise

</ul></ul></details></li><li><details><summary>based on a criterion, and output two Observables: those that match the criterion and those that do not</summary><ul><ul>

https://rxjs.dev/api/operators/partition

</ul></ul></details></li><li><details><summary>in batches of a particular size</summary><ul><ul><li><details><summary>and emit the group as an array</summary><ul><ul>

https://rxjs.dev/api/operators/bufferCount

</ul></ul></details></li><li><details><summary>and emit the group as a nested Observable</summary><ul><ul>

https://rxjs.dev/api/operators/windowCount

</ul></ul></details></li></ul></ul></details></li><li><details><summary>based on time</summary><ul><ul><li><details><summary>and emit the group as an array</summary><ul><ul>

https://rxjs.dev/api/operators/bufferTime

</ul></ul></details></li><li><details><summary>and emit the group as a nested Observable</summary><ul><ul>

https://rxjs.dev/api/operators/windowTime

</ul></ul></details></li></ul></ul></details></li><li><details><summary>until another Observable emits</summary><ul><ul><li><details><summary>and emit the group as an array</summary><ul><ul>

https://rxjs.dev/api/operators/buffer

</ul></ul></details></li><li><details><summary>and emit the group as a nested Observable</summary><ul><ul>

https://rxjs.dev/api/operators/window

</ul></ul></details></li></ul></ul></details></li><li><details><summary>based on the emissions of an Observable created on-demand</summary><ul><ul><li><details><summary>and emit the group as an array</summary><ul><ul>

https://rxjs.dev/api/operators/bufferWhen

</ul></ul></details></li><li><details><summary>and emit the group as a nested Observable</summary><ul><ul>

https://rxjs.dev/api/operators/windowWhen

</ul></ul></details></li></ul></ul></details></li><li><details><summary>based on another Observable for opening a group, and an Observable for closing a group</summary><ul><ul><li><details><summary>and emit the group as an array</summary><ul><ul>

https://rxjs.dev/api/operators/bufferToggle

</ul></ul></details></li><li><details><summary>and emit the group as a nested Observable</summary><ul><ul>

https://rxjs.dev/api/operators/windowToggle

</ul></ul></details></li></ul></ul></details></li><li><details><summary>based on a key calculated from the emitted values</summary><ul><ul>

https://rxjs.dev/api/operators/groupBy

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to start a new Observable for each value</summary><ul><ul><li><details><summary>and emit the values from all nested Observables in parallel</summary><ul><ul><li><details><summary>where the nested Observable is the same for every value</summary><ul><ul>

https://rxjs.dev/api/operators/mergeMapTo

</ul></ul></details></li><li><details><summary>where the nested Observable is calculated for each value</summary><ul><ul>

https://rxjs.dev/api/operators/mergeMap

</ul></ul></details></li></ul></ul></details></li><li><details><summary>and emit the values from each nested Observable in order</summary><ul><ul><li><details><summary>where the nested Observable is the same for every value</summary><ul><ul>

https://rxjs.dev/api/operators/concatMapTo

</ul></ul></details></li><li><details><summary>where the nested Observable is calculated for each value</summary><ul><ul>

https://rxjs.dev/api/operators/concatMap

</ul></ul></details></li></ul></ul></details></li><li><details><summary>and cancel the previous nested Observable when a new value arrives</summary><ul><ul><li><details><summary>where the nested Observable is the same for every value</summary><ul><ul>

https://rxjs.dev/api/operators/switchMapTo

</ul></ul></details></li><li><details><summary>where the nested Observable is calculated for each value</summary><ul><ul>

https://rxjs.dev/api/operators/switchMap

</ul></ul></details></li></ul></ul></details></li><li><details><summary>and ignore incoming values while the current nested Observable has not yet completed</summary><ul><ul>

https://rxjs.dev/api/operators/exhaustMap

</ul></ul></details></li><li><details><summary>and recursively start a new Observable for each new value</summary><ul><ul>

https://rxjs.dev/api/operators/expand

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to perform custom operations</summary><ul><ul>

https://rxjs.dev/api/operators/pipe

</ul></ul></details></li><li><details><summary>I want to share a subscription between multiple subscribers</summary><ul><ul><li><details><summary>using a conventional Subject</summary><ul><ul><li><details><summary>and start it as soon as the first subscriber arrives</summary><ul><ul>

https://rxjs.dev/api/operators/share

</ul></ul></details></li><li><details><summary>and start it manually or imperatively</summary><ul><ul>

https://rxjs.dev/api/operators/publish

</ul></ul></details></li></ul></ul></details></li><li><details><summary>using a BehaviorSubject</summary><ul><ul>

https://rxjs.dev/api/operators/publishBehavior

</ul></ul></details></li><li><details><summary>using a ReplaySubject</summary><ul><ul>

https://rxjs.dev/api/operators/publishReplay

</ul></ul></details></li><li><details><summary>using an AsyncSubject</summary><ul><ul>

https://rxjs.dev/api/operators/publishLast

</ul></ul></details></li><li><details><summary>using a specific subject implementation</summary><ul><ul>

https://rxjs.dev/api/operators/multicast

</ul></ul></details></li></ul></ul></details></li><li><details><summary>when an error occurs</summary><ul><ul><li><details><summary>I want to start a new Observable</summary><ul><ul>

https://rxjs.dev/api/operators/catchError

</ul></ul></details></li><li><details><summary>I want to re-subscribe</summary><ul><ul><li><details><summary>immediately</summary><ul><ul>

https://rxjs.dev/api/operators/retry

</ul></ul></details></li><li><details><summary>when another Observable emits</summary><ul><ul>

https://rxjs.dev/api/operators/retryWhen

</ul></ul></details></li></ul></ul></details></li></ul></ul></details></li><li><details><summary>when it completes</summary><ul><ul><li><details><summary>I want to re-subscribe</summary><ul><ul><li><details><summary>immediately</summary><ul><ul>

https://rxjs.dev/api/operators/repeat

</ul></ul></details></li><li><details><summary>when another Observable emits</summary><ul><ul>

https://rxjs.dev/api/operators/repeatWhen

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to start a new Observable</summary><ul><ul>

https://rxjs.dev/api/operators/concat

</ul></ul></details></li></ul></ul></details></li><li><details><summary>when it completes, errors or unsubscribes, I want to execute a function</summary><ul><ul>

https://rxjs.dev/api/operators/finalize

</ul></ul></details></li><li><details><summary>I want to change the scheduler</summary><ul><ul><li><details><summary>that routes calls to subscribe</summary><ul><ul>

https://rxjs.dev/api/operators/subscribeOn

</ul></ul></details></li><li><details><summary>that routes values to observers</summary><ul><ul>

https://rxjs.dev/api/operators/observeOn

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to combine this Observable with others, and</summary><ul><ul><li><details><summary>I want to receive values only from the Observable that emits a value first</summary><ul><ul>

https://rxjs.dev/api/operators/race

</ul></ul></details></li><li><details><summary>I want to output the values from either of them</summary><ul><ul>

https://rxjs.dev/api/operators/merge

</ul></ul></details></li><li><details><summary>I want to output a value computed from values of the source Observables</summary><ul><ul><li><details><summary>using the latest value of each source whenever any source emits</summary><ul><ul>

https://rxjs.dev/api/operators/combineLatest

</ul></ul></details></li><li><details><summary>using the latest value of each source only when the primary Observable emits</summary><ul><ul>

https://rxjs.dev/api/operators/withLatestFrom

</ul></ul></details></li><li><details><summary>using each source value only once</summary><ul><ul>

https://rxjs.dev/api/operators/zip

</ul></ul></details></li></ul></ul></details></li></ul></ul></details></li></ul></ul></details></li><li><details><summary>I have some Observables to combine together as one Observable, and</summary><ul><ul><li><details><summary>I want to receive values only from the Observable that emits a value first</summary><ul><ul>

https://rxjs.dev/api/operators/race

</ul></ul></details></li><li><details><summary>I want to be notified when all of them have completed</summary><ul><ul>

https://rxjs.dev/api/operators/forkJoin

</ul></ul></details></li><li><details><summary>I want to output the values from either of them</summary><ul><ul>

https://rxjs.dev/api/operators/merge

</ul></ul></details></li><li><details><summary>I want to output a value computed from values of the source Observables</summary><ul><ul><li><details><summary>using the latest value of each source whenever any source emits</summary><ul><ul>

https://rxjs.dev/api/operators/combineLatest

</ul></ul></details></li><li><details><summary>using each source value only once</summary><ul><ul>

https://rxjs.dev/api/operators/zip

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to subscribe to each in order</summary><ul><ul>

https://rxjs.dev/api/operators/concat

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I have no Observables yet, and</summary><ul><ul><li><details><summary>I want to create a new Observable</summary><ul><ul><li><details><summary>using custom logic</summary><ul><ul>

https://rxjs.dev/api/operators/Observable

</ul></ul></details></li><li><details><summary>using a state machine similar to a for loop</summary><ul><ul>

https://rxjs.dev/api/operators/generate

</ul></ul></details></li><li><details><summary>that throws an error</summary><ul><ul>

https://rxjs.dev/api/operators/throwError

</ul></ul></details></li><li><details><summary>that just completes, without emitting values</summary><ul><ul>

https://rxjs.dev/api/operators/EMPTY

</ul></ul></details></li><li><details><summary>that never emits anything</summary><ul><ul>

https://rxjs.dev/api/operators/NEVER

</ul></ul></details></li><li><details><summary>from an existing source of events</summary><ul><ul><li><details><summary>coming from the DOM or Node.js or similar</summary><ul><ul>

https://rxjs.dev/api/operators/fromEvent

</ul></ul></details></li><li><details><summary>that uses an API to add and remove event handlers</summary><ul><ul>

https://rxjs.dev/api/operators/fromEventPattern

</ul></ul></details></li></ul></ul></details></li><li><details><summary>from a Promise or an event source</summary><ul><ul>

https://rxjs.dev/api/operators/from

</ul></ul></details></li><li><details><summary>that iterates</summary><ul><ul><li><details><summary>over the values in an array</summary><ul><ul>

https://rxjs.dev/api/operators/from

</ul></ul></details></li><li><details><summary>over values in a numeric range</summary><ul><ul>

https://rxjs.dev/api/operators/range

</ul></ul></details></li><li><details><summary>over prefined values given as arguments</summary><ul><ul>

https://rxjs.dev/api/operators/of

</ul></ul></details></li></ul></ul></details></li><li><details><summary>that emits values on a timer</summary><ul><ul><li><details><summary>regularly</summary><ul><ul>

https://rxjs.dev/api/operators/interval

</ul></ul></details></li><li><details><summary>with an optional initial delay</summary><ul><ul>

https://rxjs.dev/api/operators/timer

</ul></ul></details></li></ul></ul></details></li><li><details><summary>which is built on demand when subscribed</summary><ul><ul>

https://rxjs.dev/api/operators/defer

</ul></ul></details></li></ul></ul></details></li><li><details><summary>I want to convert a callback to an Observable</summary><ul><ul><li><details><summary>supporting a conventional callback API</summary><ul><ul>

https://rxjs.dev/api/operators/bindCallback

</ul></ul></details></li><li><details><summary>supporting Node.js callback style API</summary><ul><ul>

https://rxjs.dev/api/operators/bindNodeCallback

</ul></ul></details></li></ul></ul></details></li></ul></ul></details></li></ul></ul>