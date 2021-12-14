The Star Trek Library is created from a group of modules, that can be expanded upon.
Modules need to be placed as a folder into "lua/star_trek/" and have to contain a "sh_index.lua" from which all other files have to be loaded.

A typical module Index file would look like this:

`
Star_Trek:RequireModules("sections")

Star_Trek.Damage = Star_Trek.Damage or {}

if CLIENT then
	include("sh_config.lua")
	include("cl_damage.lua")
end

if SERVER then
	AddCSLuaFile("sh_config.lua")
	AddCSLuaFile("cl_damage.lua")

	include("sh_config.lua")
	include("sv_damage.lua")
end
`