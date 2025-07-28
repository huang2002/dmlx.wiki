# dmlx.property

## param

```python
def param(cls: type[click.Parameter], *args, **kwargs) -> property
```

Create a param property that is to be read from the experiment command.
(This is a helper function that invokes `experiment.param()` on the
active experiment in current context.)

## argument

```python
def argument(*args, **kwargs) -> property
```

Create an argument property that is to be read from the experiment command.
(This is a helper function that invokes `experiment.argument()` on the
active experiment in current context.)

## option

```python
def option(*args, **kwargs) -> property
```

Create an option property that is to be read from the experiment command.
(This is a helper function that invokes `experiment.option()` on the
active experiment in current context.)

## component

```python
def component(locator_source: property | str, *args, **kwargs) -> property
```

Create a component property that acts as a component factory.
(The extra args are passed to `Component` to create the underlying factory.)

