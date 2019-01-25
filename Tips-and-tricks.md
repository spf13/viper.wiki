# Tips and tricks

Let's collect some more or less obvious tips here.

<details><summary>Customized unmarshaling</summary>
<p>

If you need to customize unmarshaling look at [mapstructure config options](https://godoc.org/github.com/mitchellh/mapstructure#DecoderConfig) and you can set it like that:

```go
// if you need error on unknown fields in your config file
viper.Unmarshal(&f.d, func(config *mapstructure.DecoderConfig) {                                                          
        config.ErrorUnused = true                                                                                                    
    })
```

</p>
</details>