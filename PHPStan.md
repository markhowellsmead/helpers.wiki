## phpstan.neon

For use in a WordPress Theme. 

```neon
parameters:
  phpVersion: 80324
  level: 5
  excludePaths:
    - vendor/*
    - node_modules/*
  scanDirectories:
    - ../../plugins
```