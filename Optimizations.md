``` javascript
rangeByStep(start, end, step).slice(m, n) === rangeByStep(start + step * m, Math.min(end, start + step * n))
```

``` javascript
rangeByStep(start, end, step).nth(n) === start + step * n < end ? start + step * n : undefined
```

``` javascript
iterable.map(f).map(g) === iterable.map(e => f(g(e)))
```

``` javascript
iterable.filter(f).filter(g) === iterable(e => f(e) && g(e))
```

``` javascript
iterable.filter(f).uniq() === iterable.uniq().filter(f)
```

``` javascript
iterable.filter(f).uniqBy(g) === iterable.uniqBy(g).filter(f)
```


``` javascript
iterable.filter(f).uniqWith(g) === iterable.uniqWith(g).filter(f)
```

``` javascript
rangeByStep(start, end, step).repeat(Infinity).slice(m, n) === rangeByStep((start + step * m) % (end - start), (start + step * n) % (end - start))
```

``` javascript
rangeByStep(start, end, step).repeat(Infinity).nth(n) === start + step * n < end ? start + step * n : undefined 
```

``` javascript
iterable.repeat(n).filter(f) === iterable.filter(f).repeat(n)
```

``` javascript
iterable.repeat(n).map(f) === iterable.map(f).repeat(n)
```

``` javascript
iterable.permutations().flatten(1).uniq() === iterable
```

``` javascript
iterable.power().flatten(1).uniq() === iterable
```

```
iterable.map(e => [e].repeat(n)).uniq() === iterable
```