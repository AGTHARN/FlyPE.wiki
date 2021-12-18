# Developer Documentation
This page will guide you through the use of FlyPE's API. Do not copy this documentation blindly and use only what you need!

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

### Database
### MessageTranslator (DEPRECATED)
### Integration
### Flight
### SoundList
### SoundManager
### ParticleList
### ParticleManager
### EffectList
### EffectManager
### CapeList
### CapeManager
### FlightForm
### SoundForm
### ParticleForm
### EffectForm