The Star Trek Library is created from a group of modules, that can be expanded upon.
Modules need to be placed as a folder into "lua/star_trek/" and have to contain a "sh_index.lua" from which all other files have to be loaded.

A typical module Index file would look like this:

`
---------------------------------------
--           Alert | Index           --
---------------------------------------

Star_Trek:RequireModules()

Star_Trek.Alert = Star_Trek.Alert or {}

if SERVER then
	AddCSLuaFile("sh_config.lua")
	AddCSLuaFile("sh_sounds.lua")
	AddCSLuaFile("cl_alert.lua")

	include("sh_config.lua")
	include("sh_sounds.lua")
	include("sv_alert.lua")
end

if CLIENT then
	include("sh_config.lua")
	include("sh_sounds.lua")
	include("cl_alert.lua")
end
`