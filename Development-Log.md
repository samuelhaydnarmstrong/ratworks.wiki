# 20 Jan 2026

Playing with a few different methods of storing information about the game right now, which may eventually need to be collapsed down:

- Wiki Scratchpad
- Tickets
- Discussions
- This Dev Log

Thinking about moving away from having dedicated units like surveyors, and instead have a _worker pool_ which is treated almost like a resource.  It can be attached to settlements or it can be detached as a unit which can then move around the map.  Would be good to consider how this could play nicely with the idea of skills (e.g. surveying and lobbying).

Would like to revisit the UI continuously with the idea of _"Can this information be told to the player implicitly in the game world, rather than explicitly in a UI component"_.

- ✅ Upgraded the screen size to 1080 x 720.  Need to look at responsive screen resolution next.
- ✅ Added inventory screen to the Station with the ability to buy workers.
- ✅ First global variable with money!