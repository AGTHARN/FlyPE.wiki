# Developer Documentation
![devdoc](https://media.discordapp.net/attachments/489366022172966922/922049514678931456/devdoc.png?width=1261&height=254)

This page will guide you through the use of FlyPE's API. The purpose of this documentation is to solely make it easier to explore. Do not copy this documentation blindly and use only what you need! This requires basic PHP knowledge!

***NOTE: THE DOCUMENTATION IS BASED ON AN UNRELEASED/UNPUSHED VERSION OF FLYPE!***

***CURRENTLY UPDATED FOR: v5.2.0***

## Getting Started
### Getting FlyPE Instance
> Start by getting an instance of the plugin.
> Make sure that FlyPE has loaded in before using.
> ```php
> $flyPE = Server::getInstance()->getPluginManager()->getPlugin('FlyPE');
> ```

### Getting FlyPE's Classes
> Upon getting an instance of the plugin, you'll have access to all the classes in the plugin.
> They can be accessed through the class properties as shown below.
> ```php
> $flyPE = Server::getInstance()->getPluginManager()->getPlugin('FlyPE');
>
> //$util = $flyPE->util;
> //$config = $flyPE->config;
> //$dataBase = $flyPE->dataBase;
> 
> //$economy = $flyPE->economy;
> //$sessionManager = $flyPE->sessionManager;
> //$integration = $flyPE->integration;
> //$flight = $flyPE->flight;
> 
> //$soundList = $flyPE->soundList;
> //$soundManager = $flyPE->soundManager;
> //$particleList = $flyPE->particleList;
> //$particleManager = $flyPE->particleManager;
> //$effectList = $flyPE->effectList;
> //$effectManager = $flyPE->effectManager;
> //$capeList = $flyPE->capeList;
> //$capeManager = $flyPE->capeManager;
> 
> //$flightForm = $flyPE->flightForm;
> //$soundForm = $flyPE->soundForm;
> //$particleForm = $flyPE->particleForm;
> //$effectForm = $flyPE->effectForm;
> //$capeForm = $flyPE->capeForm;
> ```

## API Usage
### Util
> This class is used to keep code that cannot be classified into a specific class.
> ```php
> /** Schedules repeating tasks. */
> public function prepareTasks(): void
> /** Prepares cosmetics by excluding cosmetics based on the cosmetic config. */
> public function prepareCosmetics(): void
> /** Sends a translated message to a player. **(DEPRECATED)** */
> public function sendTranslated(CommandSender $sender, string $id): void
> ```
***
### Config
> This class is used to manage configs.
> ```php
> /** @var pocketmine\utils\Config[] */
> public array $configs;
>
> /** Returns a config value in a file. Look at generateConfigs() for file name. */
> public function getConfig(string $fileName, string $configName): mixed
> /** Returns the default config value in the plugin. Used as a backup value for config values. */
> public function getConfigDefault(string $fileName, string $configName): mixed
> /** Generates all the configs in plugin data automatically. */
> public function generateConfigs(): void
> /** Checks the version of the config files and takes action. */
> public function checkConfigs(): bool
> /** Update the configs to the configs in the plugin. */
> public function updateConfigs(array $configTypes): void
> /** Updates the languages to the languages in the plugin. */
> public function updateLanguageFiles(): void
> /** Saves all resources/files in the plugin data folder. */
> public function saveAllResources(): void
> /** Reloads all the configs. */
> public function reloadConfigs(): void
> ```
***
### Database
> This class is used to manage database providers.
> ```php
> public const SQLITE = 'sqlite';
> public const MYSQL = 'mysql';
> public const YAML = 'yaml';
> public const JSON = 'json';
> 
> /** @var DataConnector */
> public DataConnector $libasynql;
> 
> /** Initialize databases based on type. */
> public function initDB(): void
> /** Disable databases based on type. */
> public function runDisable(): void
> /** Returns the default keys and values of database. */
> public function getDefaults(Player $player): array
> /** Returns the type of database. */
> public function getType(): string
> ```
***
### Economy
> This class is used to manage economy.
> ```php
> /** Returns an array of present economy plugins. Returns null if none found. */
> public function getEconomyPlugin(): ?array
> ```
***
### SessionManager
> This class is used to manage player sessions.
> ```php
> /** Registers a new session for a player. */
> public function registerSession(Player $player): void
> /** Returns all player sessions. */
> public function getSessions(): array
> /** Returns a player's session by player. */
> public function getSessionByPlayer(Player $player): PlayerSession
> /** Returns a player's session by name. */
> public function getSessionByName(string $playerName): PlayerSession
> /** Returns a player's session by UUID. */
> public function getSessionByUUID(string $uuid): PlayerSession
> ```
***
### PlayerSession
> This class is used to manage a player session.
> ```php
> /** Sends the player a translated message based on the id given. */
> public function sendTranslated(string $id, bool $includePrefix = true): void
> /** Returns a translated message based on the id given. */
> public function getTranslated(string $id, bool $includePrefix = true): string
> /** Reduces money the player has for an economy plugin. Returns successful or not. */
> public function reduceMoney(float $amount): bool
> /** Returns the player. */
> public function getPlayer(): Player
> /** Returns the database provider for the player. */
> public function getProvider(): Provider
> ```
***
### Provider 
> This class is used to manage a player's data. (SQ & Data)
> ```php
> /** Sets a data value for a data key. */
> public function setData(string $key, mixed $value): void
> /** Returns the data value for a data key. */
> public function extractData(string $key): mixed
> /** Returns all data. */
> public function getData(): array
> /** Saves the data. (Check SQ & Data) */
> public function saveData(): void
> ```
***
### Integration
> This class is used to manage integration with other plugins.
> ```php
> /** Returns whether another flight plugin is detected and will make a warning. */
> public function checkFlightPlugins(): bool
> /** Returns the names of the flight plugins detected. */
> public function getFlightPlugins(): array
> /** Returns whether plugin integration is required. */
> public function isAdjustmentRequired(Player $player): bool
> /** Returns the [name, instance] of integration plugins detected. */
> public function getIntegrationPlugins(): array
> ```
***
### Flight
> This class is used to manage flight for players/worlds.
> ```php
> /** Toggles flight for a player and adjusts based on parameters given. Returns successful or not. */
> public function toggleFlight(Player $player, ?bool $toggleMode = null, ?int $flightTime = null, bool $ignoreWorld = false): bool
> /** Returns whether flight is toggled for a player, including flight state check. */
> public function isFlightToggled(Player $player, bool $strictCheck = false): bool
> /** Returns whether gamemode is allowed. */
> public function isGamemodeAllowed(Player $player): bool
> /** Returns whether the world given is allowed. */
> public function isWorldAllowed(World $world): bool
> ```
***
### SoundList
> This class is used to list all available sounds.
> ```php
> /** @var string[] */
> public array $allSounds; // check source code
>
> /** Removes sounds that are excluded based on the cosmetic config. */
> public function excludeSounds(): void
> ```
***
### SoundManager
> This class is to manage sounds.
> ```php
> /** Sets toggle flight sound for a player. */
> public function setFlightSound(Player $player, string $soundName): void
> /** Removes toggle flight sound for a player. */
> public function removeFlightSound(Player $player): void
> /** Returns sound based on the sound name given. Returns null if doesn't exist. */
> public function getSoundFromString(string $soundName): ?Sound
> ```
***
### ParticleList
> This class is used to list all available particles.
> ```php
> /** @var string[] */
> public array $allParticles; // check source code
>
> /** Removes particles that are excluded based on the cosmetic config. */
> public function excludeParticles(): void
> ```
***
### ParticleManager
> This class is
> ```php
> /** Adds a new player particle session which would be handled in a task. Returns successful or not. */
> public function addParticleSession(Player $player, string $particleReal): bool
> /** Removes player particle session if it exists. Returns successful or not. */
> public function removeParticleSession(Player $player): bool
> /** Sets flight particle for a player. */
> public function setFlightParticle(Player $player, string $particleName): void
> /** Removes flight particle for a player. */
> public function removeFlightParticle(Player $player): void
> /** Returns particle based on the particle name given. Returns null if doesn't exist. */
> public function getParticleFromString(string $particleName): ?Particle
> /** Returns all player particle sessions. */
> public function getParticleSessions(): array
> ```
***
### EffectList
> This class is
> ```php
> /** @var string[] */
> public array $allEffects; // check source code
> 
> /** Removes effects that are excluded based on the cosmetic config. */
> public function excludeEffects(): void
> ```
***
### EffectManager
> This class is
> ```php
> /** Adds a new player effect session which would be handled in a task. Returns successful or not. */
> public function addEffectSession(Player $player, string $effectReal): bool
> /** Removes player effect session if it exists. Returns successful or not. */
> public function removeEffectSession(Player $player): bool
> /** Sets flight effect for a player. */
> public function setFlightEffect(Player $player, string $effectName): void
> /** Removes flight effect for a player. */
> public function removeFlightEffect(Player $player): void
> /** Returns effect based on the effect name given. Returns null if doesn't exist. */
> public function getEffectFromString(string $effectName): ?Effect
> /** Returns all player effect sessions. */
> public function getEffectSessions(): array
> ```
***
### CapeList
> This class is
> ```php
> /** */
> 
> ```
***
### CapeManager
> This class is
> ```php
> /** */
> 
> ```
***
### FlightForm
> This class is
> ```php
> /** */
> 
> ```
***
### SoundForm
> This class is
> ```php
> /** */
> 
> ```
***
### ParticleForm
> This class is
> ```php
> /** */
> 
> ```
***
### EffectForm
> This class is
> ```php
> /** */
> 
> ```