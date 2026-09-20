
![[_Footer]]

# GitHub and Obsidian Syntax Differences

In order to keep the repo compatible with both GitHub and Obsidian, we will use the following rules:
- When linking to other documents, always use WikiLinks (e.g. `[[AFile]]`) and not the URL format (e.g. `[AFile](/AFolder/AFile.md)`)
	- When using WikiLinks, do not change the display text, as GitHub expects the display text before the filename, and Obsidian expects the display text after the filename
		- GitHub: `[[GitHub Display Text|AFile]]`
		- Obsidian: `[[AFile|Obsidian Display Text]]`
	- In order to avoid using requiring display text or showing paths to files, all files in the repository should have a unique name
- When adding images, Obsidian expects a `!` before the WikiLink (e.g. `![[picture.jpg]]`), while GitHub only requires the WikiLink (e.g. `[[picture.jpg]]`)
	- When editing in GitHub's editor, please do not remove the preceding `!`.

# Folder Structure

- Campaign Name
	- GM Notes/
		- CampaignID Session Prep.md
		- CampaignID Session 1 Prep.md
	- Historic Events/
		- (This could be historic events in the realm's history, or major flashbacks or moments of a character's backstory.)
	- Locations/
	- NPCs and Factions/
	- Player Characters/
	- Artifacts and Items/
	- CampaignID Session 1.md
	- CampaignID Session 2.md
	- CampaignID Homepage.md

- All campaigns will have a longer name and a single word ID.
- E.g.
	- Campaign Name: `Chaos Goblins!!`
	- Campaign ID: `Goblins`

# The Sidebar

The [[_Sidebar]] is used on GitHub's web viewer and is generated based on this [Python Script (for GitLab)](https://github.com/WyvernDiscoSpear/Create-Sidebar-for-GitHub-Wiki).