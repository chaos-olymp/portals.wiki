# Permissions
| Object                                                                     | Permission            |
|----------------------------------------------------------------------------|-----------------------|
| Owner-access to all portals                                                | `portals.admin`       |
| Command: `/portals help`                                                   | *not exists*          |
| Command: `/portals create <name>`                                          | `portals.create`      |
| Command: `/portals info <id\|name>`                                        | `portals.info`        |
| Command: `/portals link <origin-id\|origin-name> <target-id\|target-name>` | `portals.link`        |
| Command: `/portals list`                                                   | `portals.list`        |
| Command: `/portals list -public`                                           | `portals.list.public` |
| Command: `/portals list -all`                                              | `portals.list.all`    |
| Command: `/portals modify <id\|name> <property> <value...>`                | `portals.modify`      |
| Command: `/portals remove <id\|name>`                                      | `portals.remove`      |