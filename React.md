## Links

* [React Hook Form](https://react-hook-form.com/)

## Array map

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