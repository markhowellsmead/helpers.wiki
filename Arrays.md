## Sort multidimensional array by subelement key

```
$team = array(
    [0] = array(
        'first_name' => 'Mark',
        'last_name' => 'Howells-Mead'
    ),
    [1] = array(
        'first_name' => 'Ansel',
        'last_name' => 'Adams'
    )
);

usort($team, function ($first, $second) {
    return (string) $first['last_name'] > (string) $second['last_name'];
});

// Result: array will be resorted alphabetically, with Adams in first place
```