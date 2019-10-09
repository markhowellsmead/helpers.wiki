## All

```bash
git ls-files | xargs wc -l
```

## Only CSS

```bash
git ls-files | grep css | xargs wc -l
```

## Only PHP

```bash
git ls-files | grep php | xargs wc -l
```
