# Custom BZDB Zones

A BZFlag plug-in that introduces the `bzdbzone` map object.

## Requirements

- C++11
- BZFlag 2.4.14+

## Usage

### Loading the plug-in

This plug-in does not take any special configuration options at load time.

```
-loadplugin CustomBZDBZones
```

### Custom Map Objects

```text
# Rectangle
bzdbzone
  position <x> <y> <z>
  size <x> <y> <z>
  rotation <rot>
  bzdbvariable <variable> <value>
  message <message>
end
```

```text
# Cylinder
bzdbzone
  position <x> <y> <z>
  height <height>
  radius <radius>
  bzdbvariable <variable> <value>
  message <message>
end
```

- `bzdbvariable` - set a BZDB variable. Can be used with any variable, but try to only change 
variables that make sense.
- `message` (optional) - set a message that will be displayed to any player who enters the 
zone. Does not require quotation marks.
