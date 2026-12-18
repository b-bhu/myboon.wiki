# Entity Management

**The goal is to put the right information in the right place so a person or an agent can understand how a situation developed.** The current version is [[V4 Design|V4-Design]].

Imagine opening a headline about Anthropic shares rising. What had the company announced? What had changed since the previous week? Which reports were retelling the same event? A useful history lets you investigate those questions without assuming that every earlier event caused the price move.

We call that history **scoped context**. The scope is an entity, such as a company, person, asset or event. Think of each entity as a shelf in a news library. Someone opening Anthropic’s shelf should find the developments that explain its history, with enough evidence to check the original reports.

Three roles share that responsibility. The **Scout** brings in reports. The **Analyst** reads the available description and recommends a shelf using the library’s existing catalog. The **Entity Manager** maintains the collection on that shelf.

An unmatched report tells us where to look for gaps. While the system is young, we inspect examples to learn whether the catalog needs an alias, a new entity, or a change in how the Analyst searches. Sometimes no shelf is appropriate. The automated pipeline can finish without waiting for someone to review each miss.

The [[Feed]] is one way people use this context. In the code and older design notes, `atlas` is the database schema where the system stores it.

## Current design

- [[V4 Design|V4-Design]]
  - [Overview](https://github.com/b-bhu/myboon/wiki/V4-Design#overview)
  - [Scout](https://github.com/b-bhu/myboon/wiki/V4-Design#scout)
  - [Analyst](https://github.com/b-bhu/myboon/wiki/V4-Design#analyst)
  - [Entity Manager](https://github.com/b-bhu/myboon/wiki/V4-Design#entity-manager)

For the product motivation, see [[Why MyBoon exists|Why-MyBoon-exists]]. For past tradeoffs, see [[Decision Log|Decision-Log]] D37, D38 and D40.
