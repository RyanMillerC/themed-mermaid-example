# Example Markdown file with Themed Mermaid Diagram

```mermaid
---
title: Example diagram
---

%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#fff',
      'primaryTextColor': '#000',
      'primaryBorderColor': '#5a5b5d',
      'lineColor': '#005288',
      'secondaryColor': '#c0c2c4',
      'tertiaryColor': '#fff'
    }
  }
}%%

graph LR
Example["Some Object"] --> Other["Another Object"]
```
