
| Factor  | Matrix | Chat-SE |
|--|--|--|
| Client Platforms | <ul><li>Web (multiple, open source)</li><li>Android (native)</li><li>iOS (native)</li><li>Desktop (Win/Mac/Lin; multiple; open source)</li></ul> | <ul><li>Web/mobile web (proprietary)</li><li>Various hacks (lacking all features, and subject to random breakage when chat code changes)</li></ul>  |
| Bot Support | First-class - officially supported | Tenuous; *allowed* but at the whims of SE, and hackish |
| Basic text formatting | Standard Markdown | Ghetto Chat Markdown (mostly the same for the very basics) |
| Strikethrough | `<del>strike</del>` | `---strike---` |
| Avatars | Upload one via client | Gravatar or upload |
| Gateway Support | Overall: Many exist & well supported<ul><li>IRC</li><li>Gitter.im</li><li>Slack</li></ul> | No official; a few hackish ones that semi-work |
| Hosting model | Decentralized | Centralized |
| E2E encryption | Supported (optional) | Unsupported (except via OTR over the top, but nobody's attempted that AFAIK) |
| Private messaging | Supported | Unsupported |
| Stars | No, but pinning messages is in the works | Yes |
| Direct msg reply | Kind-of | Yes |
| Image embedding | Works if you change the url_preview setting accordingly and install `python-lxml` - it's specific to the homeserver you're connected to | Basic oneboxing where possible + enhanced oneboxing for trusted sites |
| Image uploading | Supported | Supported |
| Voice chats | Yes | No |
| Invite-only rooms | Yes | No/Hackish (not really what it's designed for) |
| Depends on one company/individual to keep going | No | Yes |
| Stability | Beta, rough setup | Stable/highly available |
| Speed | Adequate for our needs | Excellent |
| Anti-spam/troll Mod tools | Good (banning, etc.) | Excellent |
| Terms of Use / Code of Conduct | Liberal - very open | Increasingly restrictive |
| Comparison to Discord/Slack/Gitter (Overall) | Mostly similar but lacking in *some* features / ease of setup; decentralization makes it less likely to be censored later | Pretty dissimilar in most ways. Lacks a lot of features but also has unique features they don't, like stars |
| Risks | OSS might become unmaintained and lead to bitrot | Mods might gallery / delete our room |
| Deletion | <ul><li>Anyone can delete their own messages any time</li><li>Mods/admins can delete anyone's messages any time</li></ul> | <ul><li>Users can delete their own messages within 2 minutes</li><li>Mods can delete anyone's messages any time</li></ul> | 
| Msg Editing | [None; proposed](https://github.com/matrix-org/matrix-doc/issues/682) | <ul><li>Users can edit their own messages within 2 minutes</li><li>Mods can edit anyone's messages any time</li></ul> |
| Permissions Flexibility | Custom permission groups with granular capabilities | Room Owners and Moderators - capabilities and roles are fixed |
| Limitations | Protocol doesn't scale well to huge rooms / highly federated rooms; high memory usage in Synapse reference impl. | Flag system. Getting desired changes implemented is extremely hard to impossible. |

