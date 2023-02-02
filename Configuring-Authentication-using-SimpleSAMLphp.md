Based on [text](https://opensource.stanford.edu/sunet-authentication-drupal-using-simplesamlphp) [article from Stanford Open Source Lab] (https://opensource.stanford.edu/sunet-authentication-drupal-using-simplesamlphp)

## Overview
The following files are used in configuration
* authsources.php - shows location of your certificates and default IDP
* saml20-idp-remote.php - contains metadata for your IDP provider 
* settings.php - defines path to simplesaml library ( $settings['simplesamlphp_dir'] = $_SERVER['HOME'] .'/code/private/simplesamlphp';) and redirect to primary custom domain
* config.php - various configuration parameters

