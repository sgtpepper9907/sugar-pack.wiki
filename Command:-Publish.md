## Description
Publishes a package to a SugarCRM© instance.

## Configuration
The command will look for a configuration file containing the instance credentials in two places:
1. The same directory as the package.
2. One directory up from the package (this is useful if more than one package share the same configuration).

The configuration file **must** be named _`sugar_pack.publish.json`_
The structure is as follows:

```jsonc
{
  "profiles": [
    {
      "name": "prod" //optional name used if you want to specify the publish profile.
      "instance": "https://localhost:8080/sugarcrm" // required property to specify the url of the instance.
      "username": "root" //required property to specify the username used for authentication.
      "password": "secret" //required property to specify the password used for authentication.
      "platform": "base" //optional property to specify the platform used for authentication, defaults to "base".
    }
  ]
}
```

You can define as many profiles as you want, if no profile is specified as option to the command, it will default to the first profile.

If no configuration is found, then you will need to pass the required arguments for authentication (instance, username, password) as [options to the command](#options), this options overwrite the ones specified in the config file.

## Arguments
- **package**: Path to the folder containing the package to be published.

## Options
- **--profile** : Specify the publish profile defined in the profiles file.
- **--instance | -i**:  Specify the instance's URL.
- **--username | -u**: Specify the username used for authentication in the instance.
- **--password | -p**:  Specify the password used for authentication in the instance.
- **--upgrade-type**: Type of upgrade to apply to manifest according to [semantic versioning](https://semver.org/): PATCH|MINOR|MAJOR [default: "PATCH"]
- **--skip-upgrade | -s**: Skips the manifest upgrade before publishing.