# Developer Documentation
This page will guide you through the use of FlyPE's API. Do not copy this documentation blindly and use only what you need!

***NOTE: THE DOCUMENTATION IS BASED ON AN UNRELEASED/UNPUSHED VERSION OF FLYPE!***\
***CURRENTLY UPDATED FOR: v5.2.0***

## Getting Started
### Getting FlyPE Instance
> Start by getting an instance of the plugin.
> Make sure that FlyPE has loaded in before using.
> ```php
> $flyPE = $this->plugin->getServer()->getPluginManager()->getPlugin('FlyPE');
> ```

### Getting FlyPE's Classes
> Upon getting an instance of the plugin, you'll have access to all the classes in the plugin.
> They can be accessed through the class properties as shown below.
> ```php
> $flyPE = $this->plugin->getServer()->getPluginManager()->getPlugin('FlyPE');
>
> //$config = $flyPE->config;
> //$dataBase = $flyPE->dataBase;
> 
> //$messageTranslator = $flyPE->messageTranslator;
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
### MessageTranslator (DEPRECATED)
> This class is
> ```php
> /** */
> 
> ```
***
### Integration
> This class is
> ```php
> /** */
> 
> ```
***
### Flight
> This class is
> ```php
> /** */
> 
> ```
***
### SoundList
> This class is
> ```php
> /** */
> 
> ```
***
### SoundManager
> This class is
> ```php
> /** */
> 
> ```
***
### ParticleList
> This class is
> ```php
> /** */
> 
> ```
***
### ParticleManager
> This class is
> ```php
> /** */
> 
> ```
***
### EffectList
> This class is
> ```php
> /** */
> 
> ```
***
### EffectManager
> This class is
> ```php
> /** */
> 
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