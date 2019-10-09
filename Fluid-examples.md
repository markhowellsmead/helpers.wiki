# Array comparison
````
<f:if condition="{0:user.number, 1:user.zip} == {0:123, 1:01234}">
…
</f:if>
````

# Multiple conditions
In TYPO3 v8, ``f:if`` [supports this directly](http://stackoverflow.com/a/37392374/1750646). For older cores, use [VHS](https://github.com/FluidTYPO3/vhs/issues/493#issuecomment-138491621)' ``v:if``.

````
<v:if stack="{0: '{flex.optionShowDescription}', 1: '||', 2: '{flex.optionShowCustomField1}', 3: '||', 4: '{flex.optionShowCustomField2}'}">
    // Do stuff
</v:if>

<v:if stack="{0: '{flex.optionShowDescription}', 1: '&&', 2: '{flex.optionShowCustomField1}'}">
    // Do stuff
</v:if>