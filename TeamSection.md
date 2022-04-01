Hosts a collection of [[TeamCard]] components.

### Props
The TeamSection itself has no props. It only surrounds the [[TeamCard]] elements, which intern have to be wrapped with ```<template></template>```

### Usage
```
<team-section>
  <template>
    <team-card role="Produktion" name="Finn-Oliver Walter (Schnitt | Ton-Mischung), Kilian Herde (Farben)"><team-card>
  </template>
  <template>
    <team-card role="Kamera" name="Sonja Marschall, Finn Walter"><team-card>
  </template>
  <template>
    <team-card role="Kamera" name="Finn-Oliver Walter, Lucas Kolinger"><team-card>
  </template>
  <template>
    <team-card role="Produktion" name="Finn-Oliver Walter (Schnitt | Ton-Mischung), Kilian Herde (Farben)"><team-card>
  </template>
</team-section>
```

### Example-Image
![Imgur](https://i.imgur.com/qWfKUlX.png)
