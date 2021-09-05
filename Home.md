# Plans

What should the finished product roughly look like? How should it be used?

The user should be given a textarea to write some Python, and code written there is used to make "Demos".

Roughly, I think a Demo should be constructed as follows:
```python
demo = Demo(lambda, supplierList)
```

`supplierList` should be a list (in order of arguments for lambda) of objects related to ui components that can supply constants to the lambda. Maybe supplier isn't the right word, because it should also include the renderer