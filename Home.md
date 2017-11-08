 # Access Tickets Home [en|[ru](https://github.com/iymaltsev/access_tickets/wiki/%D0%94%D0%BE%D0%BC%D0%B0%D1%88%D0%BD%D1%8F%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0)]

Access tickets is Access Request System based on Redmine plugin.

Access Request System is a tool for requesting and authorizing access to administrative data in ITS-managed systems and applications.

This plugin made for approving access requests and account access to some assets such as websites, servers and other IT entities.

For any questions of this plugin (and for get full plugin version with access templates & simply approvement features, lists of expired access rights & etc) you can send email i.y.maltsev@yandex.ru

### Installation

Clone from GitHub:
```sh
cd <redmine_root_directory>/plugins
git clone https://github.com/iymaltsev/access_tickets.git access_tickets
```
Or download [ZIP-archive](https://github.com/iymaltsev/access_tickets/archive/master.zip) and extract it into "access_tickets" directory (<redmine_root_directory>/plugins/access_tickets).

And migrate plugin:
```sh
rake redmine:plugins:migrate NAME=access_tickets
```
Before start using this plugin needs to set base parameters of access_tickets via URL /settings/plugin/access_tickets.
And then set the group leaders (Groupliders can view the access of workers consisting in the respective groups)
Groups of users, for which leaders are set to be available for selection in the "Availability" when editing a resource.
Users who are in the selected group when editing a resource, the resource will be able to choose when completing an access request.

### Removing plugin:
```sh
rake redmine:plugins:migrate NAME=access_tickets VERSION=0 RAILS_ENV=production
rm -rf <redmine_root_directory>/plugins/access_tickets
```

### An example of installation and basic settings of the plugin can be found [here](https://github.com/iymaltsev/access_tickets/wiki/Example-install-plugin-to-Bitnami-Redmine-stack).

### Screenshots

![screenshot](http://www.redmine.org/attachments/download/16509/resources_list.png)

![screenshot](http://www.redmine.org/attachments/download/16510/change_resource_details.png)

![screenshot](http://www.redmine.org/attachments/download/17222/access_list.png)

### Screenshots from extended version

![screenshot](http://www.redmine.org/attachments/download/17223/ex-access-templates.png)

![screenshot](http://www.redmine.org/attachments/download/17224/ex-access-by-template.png)

![screenshot](http://www.redmine.org/attachments/download/17225/ex-change-access-expire.png)

![screenshot](http://www.redmine.org/attachments/download/17226/ex-template-agreement.png)
