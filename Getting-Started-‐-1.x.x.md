# Getting Started
### Required Reading
This guide assumes that you have some idea of what you're doing with Codecs, a serialization system from Mojang's DataFixerUpper library.

If you don't know anything about codecs, here are some resources to help explain them.
- [Codecs | Fabric Documentation](https://docs.fabricmc.net/develop/codecs)
- [Codecs | NeoForged docs](https://docs.neoforged.net/docs/datastorage/codecs/)

### Creating a Basic Config
Greenhouse Config operates mainly on one class. GreenhouseConfigHolder, this is a class that contains information about your config.

The below is a bare minimum Config Holder definition.
```java
public static final GreenhouseConfigHolder<ExampleConfig> CONFIG = new GreenhouseConfigHolder.Builder<ExampleConfig>(MOD_ID)
    .common(ExampleConfig.CODEC, ExampleConfig.DEFAULT)
    .buildAndRegister();
```

You can then get the config itself by using `GreenhouseConfigHolder#get`.

### Different Configs for Client/Server
Greenhouse Config has the client and server configs in the same class, so you'll need to make two codecs if you want a split config.

An example of a split config record can be read below.
```java
public record SplitConfig(TextColor color, ClientConfigValues clientValues) {
    public static final SplitConfig DEFAULT = new SplitConfig(TextColor.parseColor("#0095a8").getOrThrow(), ClientConfigValues.DEFAULT);

    public static final Codec<SplitConfig> SERVER_CODEC = RecordCodecBuilder.create(inst -> inst.group(
            GreenhouseConfigCodecs.defaultFieldCodec(GreenhouseConfigCodecs.commentedCodec(List.of("This is a value that exists on both the client and server."), TextColor.CODEC), "color", DEFAULT.color()).forGetter(SplitConfig::color)
    ).apply(inst, (t1) -> new SplitConfig(t1, null)));
    public static final Codec<SplitConfig> CLIENT_CODEC = RecordCodecBuilder.create(inst -> inst.group(
            GreenhouseConfigCodecs.defaultFieldCodec(GreenhouseConfigCodecs.commentedCodec(List.of("This is a value that exists on both the client and server."), TextColor.CODEC), "color", DEFAULT.color()).forGetter(SplitConfig::color),
            ClientConfigValues.CODEC.forGetter(SplitConfig::clientValues)
    ).apply(inst, SplitConfig::new));

    public static StreamCodec<FriendlyByteBuf, SplitConfig> streamCodec(SplitConfig clientConfig) {
        return ByteBufCodecs.fromCodec(TextColor.CODEC).<FriendlyByteBuf>cast().map(textColor -> new SplitConfig(textColor, clientConfig.clientValues()), SplitConfig::color);
    }

    public record ClientConfigValues(TextColor color) {
        public static final ClientConfigValues DEFAULT = new ClientConfigValues(TextColor.parseColor("#54bf6b").getOrThrow());

        public static final MapCodec<ClientConfigValues> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
                GreenhouseConfigCodecs.defaultFieldCodec(GreenhouseConfigCodecs.commentedCodec(List.of("This is a value that only exists on the client."), TextColor.CODEC), "client_color", DEFAULT.color()).forGetter(ClientConfigValues::color)
        ).apply(inst, ClientConfigValues::new));
    }
}
```

Then, all you need to do is specify a different `server` and `client` field in your builder. You can also specify `networkSerializable` for syncing the server values to clients.

```java
public static final GreenhouseConfigHolder<SplitConfig> SPLIT = new GreenhouseConfigHolder.Builder<SplitConfig>(MOD_ID)
    .server(SplitConfig.SERVER_CODEC, SplitConfig.DEFAULT)
    .client(SplitConfig.CLIENT_CODEC, SplitConfig.DEFAULT)
    .networkSerializable(SplitConfig::streamCodec)
    .buildAndRegister();
```

### Updating Your Config Format
If you update your config format, Greenhouse Config can convert any old configs to the updated format.

To do this, you are able to specify a `schemaVersion` higher than 1, and then specify `backwardCompatCommon`, `backwardsCompatServer`, or `backwardsCompatClient` to add a codec for an old config version, which will then rewrite the config file and resolve into the updated object.
```java
public static final GreenhouseConfigHolder<ExampleConfig> CONFIG = new GreenhouseConfigHolder.Builder<ExampleConfig>(MOD_ID)
    .schemaVersion(2)
    .common(ExampleConfig.CODEC, ExampleConfig.DEFAULT)
    .backwardsCompatCommon(1, ExampleConfig.CompatCodecs.V1)
    .buildAndRegister();
```