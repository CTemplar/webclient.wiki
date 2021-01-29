Webclient has 2 variable collections (It would be added for adding more Themes).

[Dark Variables](https://github.com/CTemplar/webclient/blob/dark-mode-refactoring/src/styles/base/_dark-variables.scss)

[Light Variables](https://github.com/CTemplar/webclient/blob/dark-mode-refactoring/src/styles/base/_light-variables.scss)

1. Add proper variables on both of Light, Dark
2. Update [Variable Collection](https://github.com/CTemplar/webclient/blob/dark-mode-refactoring/src/styles/_theme-variables-collection.scss) with added variables above
3. Use it with `var()` css function 

Example: 
`background-color: var(--new-background-color);`