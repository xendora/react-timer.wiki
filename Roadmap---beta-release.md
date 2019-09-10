# Props
|name   |type  |default   |description   |
|---|---|---|---|
|start   |int   |0   |Start interval from a number   |
|end   |func   |`() => true`   |Stops the timer when end condition is met. Provides current value as callback to function   |
|interval   |int   |1000   |Timer interval in ms   |
|onStart   |func   |`() => {}`   |Callback function which executes when timer starts   |
|onEnd   |func   |`() => {}`   |Callback function which executes when timer ends   |
|onTick   |func   |`(value) => value - 1`   |Callback function which executes on every interval   |

# Render props api
```js
<Timer>
{ (value) => <span>`${}`</span> }
</Timer>
```