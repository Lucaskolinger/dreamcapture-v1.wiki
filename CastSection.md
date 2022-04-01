Hosts a collection of [[CastCard]] components.
Works similar to [[TeamSection]]

### Props
The CastSection itself has no props. It only surrounds the [[CastCard]] elements, which intern have to be wrapped with ```<template></template>```

### Usage
```
<cast-section>
  <template>
    <cast-card rolename="afjiasoda" name="ajaisdoajsoi" :img="castimage"><cast-card>
  </template>
  <template>
    <cast-card rolename="afjiasoda" name="ajaisdoajsoi" :img="castimage"><cast-card>
  </template>
  <template>
    <cast-card rolename="afjiasoda" name="ajaisdoajsoi" :img="castimage"><cast-card>
  </template>
  <template>
    <cast-card rolename="afjiasoda" name="ajaisdoajsoi" :img="castimage"><cast-card>
  </template>
</cast-section>
```

### Example-Image
![Imgur](https://i.imgur.com/GAKjKmj.png)