To add buttons, you can use the default example below

```
{
      id:               'do-else',
      label:            'Do Something Else',
      url:              'https://example.com',
      showInMiniSidebar: true,
      svg: `<svg viewBox="0 0 24 24" width="24" height="24" fill="currentColor">
              <circle cx="12" cy="12" r="10"/>
            </svg>`
},
```

## id (String)
The 'id' value corresponds to the html id that the button is given

## label (String)
The 'label' value is the text that will show up after the icon in the button

## url (String)
The 'url' value is the url that the button will link to when clicked

## showInMiniSidebar (Boolean)
The 'showInMiniSidebar' value decides whether or not the button should show up in the collapsed sidebar

## svg (String)
the 'svg' value is the icon for the button in svg format