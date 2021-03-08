In this part you'll learn about another switch in r++. We'll also see how it affects the automapper.

## Overriding layer
This is the last switch, that we haven't talked about yet. It looks like this:
```cpp
OverrideLayer();
```
This switch is used for runs, therefore if we want to use it, we need to do so after creating a new run:
```cpp
NewRun();
OverrideLayer();
```
Ok so, what does it do? In short, it tells the automapper to modify the original layer. Normally, every automapper creates a copy of the layer before each run. Tests are running on the original layer, but the copy is modified. After the run, original layer is replaced with the automapped copy.<br/>
<br/>
I don't expect you to understand this, but worry not, we'll now look at some examples, to see how the automapper behaves with and without overriding switch.