## PR Review tips
## Enum 
- We can use an enum for choices for certain things, like yes or no, screen types, etc.
- use enum if choosing between 2 choices. for example fixedHeight vs autoHeight in place of having in conditional function.
```JSX
enum DomLayout {
  AutoHeight = 'autoHeight',
  Normal = 'normal',
}
const [layout, setLayout] = useState(DomLayout.Normal);
```  
## Don't repeat same thing if you are passing same variable 
- Example
```JSX
<ToggleButtonGroup value={data.length} sx={{ width: 300 }}>
            {[0, 2, 5].map((num) => (
              <ToggleButton key={num} value={num} aria-label={num.toString()} onClick={() => updateRowData(num)}>
                {num} Rows
              </ToggleButton>
            ))}
          </ToggleButtonGroup>
Above code is similar to code below.
<ToggleButtonGroup value={data.length} sx={{ width: 300 }}>
            
              <ToggleButton value='0Rows' aria-label='0Rows' onClick={() => updateRowData('0Rows')}>
                0 Rows
              </ToggleButton>
<ToggleButton value='2Rows' aria-label='2Rows' onClick={() => updateRowData('2Rows')}>
                2 Rows
              </ToggleButton>
<ToggleButton value='5Rows' aria-label='0Rows' onClick={() => updateRowData('5Rows')}>
                5 Rows
              </ToggleButton>
            ))}
          </ToggleButtonGroup>
```
## Why Index should not be used as key 
- Its not recommended to use Index as key because **if the order of items may change**. This can negatively impact performance and may cause issues with component state.

## Capitalized the first latter of string
const capitalizedStr = (str) => `${str.charAt(0).toUpperCase()}${str.slice(1)}`;

## ? mark
Always add question mark, So that you don't need to wrap Provider when unit testing.
