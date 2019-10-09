## General rules

* [Reference documentation](https://jqueryvalidation.org/reference/)
* Make sure that every field which has to be validated has a `name` attribute. Otherwise, the validation result will be applied to the first field which *jqueryvalidation* can find in the form.

## Custom validation function

```javascript
$.validator.addMethod('validTime', function(value, element) {
	// 10:00:00
	return /^([0-9]|0[0-9]|1[0-9]|2[0-3]):[0-5][0-9]$/.test(value);
}, 'Invalid time');
```