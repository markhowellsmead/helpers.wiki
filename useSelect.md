## General

```javascript
import { useSelect } from '@wordpress/data';
```

## Get post data

(Pulling `postId` and `postType` from `context`.)

```javascript
const postData = useSelect(select => {
    return select('core').getEntityRecord('postType', postType, postId);
});
```

## Get registered image sizes

```javascript
const availableImageSizes = useSelect(select => {
    return select('core/editor').getEditorSettings().imageSizes;
}, []);
```