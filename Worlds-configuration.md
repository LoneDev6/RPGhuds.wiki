# You can enable the huds in various worlds

## Enable in particular worlds

```yml
  worlds:
  - world
  - my_other_world
  - world_nether
```

## Enable in all worlds

```yml
  worlds:
  - all
```

It will match with any world name.

## Enable in all worlds which name starts with `world`

```yml
  worlds:
  - world*
```

It will match for example with: 
- world
- world_nether
- world_the_end
- world_test1
- worldabcdefg

## Enable in all worlds which name ends with `_test`

```yml
  worlds:
  - *_test
```

It will match for example with: 
- wow_test
- world_test
- any_test
- my_test