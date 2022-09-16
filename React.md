## Simple array map

```jsx
{['Keyword 1', 'Keyword 2', 'Keyword 3'].map(
    (keyword, index) => {
        return (
            <div
                key={index}
                className={`${classNameBase}__entry`}
                dangerouslySetInnerHTML={{
                    __html: keyword,
                }}
            />
        );
    }
)}
```