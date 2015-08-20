## Commands

**This is a Work In Progress!**

### Format
1. Anything surrounded by &lt; and &gt; is required argument
2. Anything surrounded by [ and ] is an optional argument

### Base Commands

| Command                | Aliases | Permission            |
| ---------------------- | ------- | --------------------- |
| /aperf &lt;command&gt; | ap      | aperf.cmd             |
| /aperf help            | ?       | aperf.cmd.help        |

## Module Commands

| Command                                      | Aliases | Permission              |
| -------------------------------------------- | ------- | ----------------------- |
| /aperf module                                | m       | aperf.cmd.module        |
| /aperf module list                           | l       | aperf.cmd.module.list   |
| /aperf module toggle &lt;module&gt; [enable] | t       | aperf.cmd.module.toggle |

## Entity Commands

| Command                                                            | Aliases | Permission                           |
| ------------------------------------------------------------------ | ------- | ------------------------------------ |
| /aperf entity &lt;command&gt;                                      | e       | aperf.cmd.module.entity              |
| /aperf entity list [group] [filter] [limit]                        | l       | aperf.cmd.module.entity.list         |
| /aperf entity listaround &lt;radius&gt; [group] [filter] [limit]   | la      | aperf.cmd.module.entity.listaround   |
| /aperf entity listnearhere &lt;radius&gt; [group] [filter] [limit] | lnh     | aperf.cmd.module.entity.listnearhere |
| /aperf entity listhere [group] [filter] [limit]                    | lh      | aperf.cmd.module.entity.listhere     |

## Spawn Limit Commands

| Command                                                 | Aliases   | Permission                            |
| ------------------------------------------------------- | --------- | ------------------------------------- |
| /aperf entity spawn &lt;command&gt;                     | s         | aperf.cmd.module.entity.spawn         |
| /aperf entity spawn list                                | l         | aperf.cmd.module.entity.spawn.list    |
| /aperf entity spawn toggle &lt;id&gt; [enable]          | t, enable | aperf.cmd.module.entity.spawn.toggle  |
| /aperf entity spawn create &lt;type&gt; &lt;options&gt; | c         | aperf.cmd.module.entity.spawn.create  |
| /aperf entity spawn remove &lt;id&gt;                   | r, rm     | aperf.cmd.module.entity.spawn.remove  |
| /aperf entity spawn edit &lt;id&gt;                     | e         | aperf.cmd.module.entity.spawn.edit    |
| /aperf entity spawn save                                | s         | aperf.cmd.module.entity.spawn.save    |
| /aperf entity spawn discard                             | d         | aperf.cmd.module.entity.spawn.discard |

### Spawn Limit Filter Commands

| Command                                                     | Aliases | Permission                               |
| ----------------------------------------------------------- | ------- | ---------------------------------------- |
| /aperf entity spawn filter                                  | f       | aperf.cmd.module.entity.spawn.filter     |
| /aperf entity spawn filter add &lt;type&gt; &lt;options&gt; | a       | aperf.cmd.module.entity.spawn.filter.add |
