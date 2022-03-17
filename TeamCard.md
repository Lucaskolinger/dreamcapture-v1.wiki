Renders a single team-list element; Has to live inside a [[TeamSection]] and to be wrapped within <template></template> tags. Each part of the name attribute seperated by a ''',``` is rendered as a single team-member tag. The icon is derived from the role-attribute and the associated link from name-attribute.

### Props
```role``` ```name``` ```link``` ```isinternal```

### Usage
```
<template>
    <team-card role="Produktion" name="Finn-Oliver Walter (Schnitt | Ton-Mischung), Kilian Herde (Farben)"><team-card>
</template>
```

### Example-Image
![Imgur](https://i.imgur.com/9t17Qxn.png)
