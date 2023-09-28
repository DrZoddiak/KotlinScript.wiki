# Events made available

INTERACTION
* onBlockLeftClick
* onBlockRightClick
* onEntityLeftClick
* onEntityRightClick

MOVE
* onEntityMove
* onPlayerMove

BLOCKS
* onBlockChange

ENTITIES
* onEntitySpawn
* onEntityDamage
* onEntityRemove
* onEntityDeath

PLAYERS
* onPlayerLogin
* onPlayerJoin
* onPlayerLeave
* onPlayerDamage
* onPlayerDeath

SERVER
* onServerStarting
* onServerStarted
* onServerStopping
* onServerStopped

## Using Events
To use events all you need is a closure `{}`
Events provide their methods from Sponge as well

[ServerStartedEvent](https://jd.spongepowered.org/spongeapi/8.2.0/org/spongepowered/api/event/lifecycle/StartedEngineEvent.html)
```kt
onServerStarted {
  //You can call cause(),context(),etc.. here
}
```

# Managers
`val | Type`
```
SpongeServer | Server
SpongePluginManager | PluginManager
SpongeCommandManager | CommandManager (Sponge)
SpongeEventManager | EventManager
SpongeServerServiceManager | ServiceProvider.ServerScoped
SpongeGameServiceManager | ServiceProvider.GameScoped
SpongeScheduler | Scheduler
SpongeAsyncSchedluer | Scheduler
Container | PluginContainer
Logger | Logger
ScriptCommandManager | CommandManager (me.zodd)
```