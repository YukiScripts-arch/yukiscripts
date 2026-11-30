-- YukiSaken | Forsaken hub for Potassium.
-- Check for table that is shared between executions.
if not shared then
	return warn("No shared, no script.")
end

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")

-- Constants.
local OBSIDIAN_REPO = "https://raw.githubusercontent.com/deividcomsono/Obsidian/3674d51ec8ca046a3b21b2bb17317eee12ecac89/"
local CONFIG_FOLDER = "YukiSaken"
local MENU_KEY = Enum.KeyCode.K

-- Detach any previous instance before building a new one.
if shared.YukiSaken then
	pcall(shared.YukiSaken.unload)
end

if not game:IsLoaded() then
	game.Loaded:Wait()
end

local localPlayer = playersService.LocalPlayer
local realRequire = require

-- Shared object handed to every feature module.
local Host = { cleanup = {}, Tabs = {}, unloaded = false, mute = function() end }

---Fetch a URL body through the executor request function.
---@param url string
---@return string?
local function httpGet(url)
	local ok, response = pcall(request, { Url = url, Method = "GET" })
	if ok and type(response) == "table" and response.Success then
		return response.Body
	end
	return nil
end

---Load a remote Lua chunk.
---@param path string
---@return any
local function loadRemote(path)
	local body = httpGet(OBSIDIAN_REPO .. path)
	if not body then
		return nil
	end

	local chunk = loadstring(body)
	if not chunk then
		return nil
	end

	local ok, result = pcall(chunk)
	return ok and result or nil
end

local Library = loadRemote("Library.lua")
if type(Library) ~= "table" then
	return warn("[YukiSaken] Obsidian UI failed to load.")
end

local ThemeManager = loadRemote("addons/ThemeManager.lua")
local SaveManager = loadRemote("addons/SaveManager.lua")

-- Accept the Content / Duration notification shape used by the feature modules.
do
	local originalNotify = Library.Notify
	Library.Notify = function(self, options, extra)
		if type(options) == "table" then
			if options.Description == nil and options.Content ~= nil then
				options.Description = tostring(options.Content)
			end
			if options.Time == nil and options.Duration ~= nil then
				options.Time = tonumber(options.Duration) or 3
			end
		end
		return originalNotify(self, options, extra)
	end
end

---Require a game module without leaking the executor environment.
---@param moduleScript ModuleScript
---@return any
local function safeRequire(moduleScript)
	local identity = getthreadidentity and getthreadidentity() or 8

	if setthreadidentity then
		setthreadidentity(2)
	end

	local ok, result = pcall(realRequire, moduleScript)

	if setthreadidentity then
		setthreadidentity(identity)
	end

	if not ok then
		error(result, 0)
	end

	return result
end

local Window = Library:CreateWindow({
	Title = "YukiSaken",
	Footer = "Forsaken",
	Size = UDim2.fromOffset(800, 600),
	Font = Enum.Font.Gotham,
	EnableSidebarResize = true,
	EnableCompacting = true,
	SidebarCompactWidth = 48,
	Center = true,
	AutoShow = true,
	Resizable = true,
	GlobalSearch = true,
	NotifySide = "Right",
	ShowCustomCursor = false,
	ShowMobileButtons = true,
	MobileButtonsSide = "Left",
	ToggleKeybind = MENU_KEY,
})

Host.Lib = Library
Host.Window = Window
Host.require = safeRequire
Host.cfgFolder = CONFIG_FOLDER

-- Tabs, in the order requested.
Host.Tabs.Player = Window:AddTab("Player", "user")
Host.Tabs.ESP = Window:AddTab("ESP", "eye")
Host.Tabs.Survivors = Window:AddTab("Survivors", "users")
Host.Tabs.Killer = Window:AddTab("Killer", "skull")
Host.Tabs.Autoblock = Window:AddTab("Autoblock", "shield")
Host.Tabs.General = Window:AddTab("General", "settings")
Host.Tabs.Items = Window:AddTab("Items", "package")
Host.Tabs.Anti = Window:AddTab("Anti", "ban")
Host.Tabs.Extra = Window:AddTab("Extra", "dices")
Host.Tabs.Credits = Window:AddTab("Credits", "heart")
local settingsTab = Window:AddTab("UI Settings", "wrench")

---Show a notification.
---@param title string
---@param text string
function Host.notify(title, text)
	pcall(function()
		Library:Notify({ Title = tostring(title), Description = tostring(text), Time = 3 })
	end)
end

---Run every module cleanup, newest first, then drop the UI.
local function unload()
	if Host.unloaded then
		return
	end
	Host.unloaded = true

	for index = #Host.cleanup, 1, -1 do
		pcall(Host.cleanup[index])
	end

	if shared.YukiSaken and shared.YukiSaken.unload == unload then
		shared.YukiSaken = nil
	end

	pcall(function()
		Library:Unload()
	end)
end

shared.YukiSaken = { unload = unload }
Library:OnUnload(function()
	if not Host.unloaded then
		unload()
	end
end)

---Run a feature module and keep going if it fails.
---@param name string
---@param moduleFn function
local function runModule(name, moduleFn)
	local ok, err = xpcall(moduleFn, function(message)
		return tostring(message) .. "\n" .. debug.traceback()
	end, Host)

	if ok then
		return
	end

	Host.notify("YukiSaken", name .. " failed to load (see console).")
end



-- Module: vex.
local function vexModule(...)
local Host = ...
local require = Host.require

-- Vex features module: movement, hitbox expander, noclip and device spoofer.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")

local PlayerTab = Host.Tabs.Player
local GeneralTab = Host.Tabs.General

-- Movement: Keep Directional Speed + Remove Movement Lock (Vex lines 243-400)
do
	local Movement = PlayerTab:AddLeftGroupbox("Movement")

	-- Module-local replacements for Vex's getgenv() state
	local disableDirSpeedConn = nil
	local disableDirMovConn = nil
	local disableDirMovRehookConn = nil
	local disableDirMovementEnabled = false

	local function getDirectionalMovement()
		local speedMultipliers = workspace:FindFirstChild("SpeedMultipliers", true)
		if not speedMultipliers then
			return nil
		end
		return speedMultipliers:FindFirstChild("DirectionalMovement")
	end

	Movement:AddCheckbox("vx_keepDirSpeed", {
		Text = "Keep Directional Speed",
		Default = false,
		Callback = function(arg)
			if disableDirSpeedConn then
				disableDirSpeedConn:Disconnect()
				disableDirSpeedConn = nil
			end

			if arg then
				disableDirSpeedConn = game:GetService("RunService").Heartbeat:Connect(function()
					local v5 = getDirectionalMovement()

					if v5 and v5:IsA("NumberValue") then
						v5.Value = 1
					end
				end)
			end
		end,
	})

	Movement:AddCheckbox("vx_removeMoveLock", {
		Text = "Remove Movement Lock",
		Default = false,
		Callback = function(disableDirMovementEnabled3)
			disableDirMovementEnabled = disableDirMovementEnabled3

			if disableDirMovementEnabled3 then
				local function fn4()
					local speedMultipliers = workspace:FindFirstChild("SpeedMultipliers", true)

					if speedMultipliers then
						if disableDirMovConn then
							disableDirMovConn:Disconnect()
						end

						disableDirMovConn = speedMultipliers.ChildAdded:Connect(function(child)
							if child.Name == "DirectionalMovement" and disableDirMovementEnabled then
								child:Destroy()
							end
						end)

						local directionalMovement = speedMultipliers:FindFirstChild("DirectionalMovement")

						if directionalMovement then
							directionalMovement:Destroy()
						end
					end
				end

				fn4()

				if disableDirMovRehookConn then
					disableDirMovRehookConn:Disconnect()
				end

				disableDirMovRehookConn = workspace.DescendantAdded:Connect(function(descendant)
					if descendant.Name == "SpeedMultipliers" and disableDirMovementEnabled then
						fn4()
					end
				end)
			else
				if disableDirMovConn then
					disableDirMovConn:Disconnect()
					disableDirMovConn = nil
				end

				if disableDirMovRehookConn then
					disableDirMovRehookConn:Disconnect()
					disableDirMovRehookConn = nil
				end
			end
		end,
	})

	-- No Wall Slowdown: frictionless body and neutral wall multipliers while hugging a wall.
	local Wall = { conn = nil, saved = {}, params = RaycastParams.new(), active = false }
	Wall.params.FilterType = Enum.RaycastFilterType.Exclude

	local function wallRestore()
		for part, props in pairs(Wall.saved) do
			pcall(function()
				if part.Parent then
					part.CustomPhysicalProperties = props or nil
				end
			end)
		end
		Wall.saved = {}
		Wall.active = false
	end

	local function wallApply(character)
		for _, part in ipairs(character:GetChildren()) do
			if part:IsA("BasePart") and Wall.saved[part] == nil then
				Wall.saved[part] = part.CustomPhysicalProperties or false
				part.CustomPhysicalProperties = PhysicalProperties.new(0.7, 0, 0, 100, 100)
			end
		end
		Wall.active = true
	end

	local function touchingWall(character, root, humanoid)
		Wall.params.FilterDescendantsInstances = { character }
		local move = humanoid.MoveDirection
		local directions = { root.CFrame.LookVector, -root.CFrame.LookVector, root.CFrame.RightVector, -root.CFrame.RightVector }
		if move.Magnitude > 0.1 then
			table.insert(directions, 1, move.Unit)
		end
		for _, direction in ipairs(directions) do
			local flat = Vector3.new(direction.X, 0, direction.Z)
			if flat.Magnitude > 0.1 then
				local hit = workspace:Raycast(root.Position, flat.Unit * 2.6, Wall.params)
				if hit and hit.Instance.CanCollide and math.abs(hit.Normal.Y) < 0.5 then
					return true
				end
			end
		end
		return false
	end

	Movement:AddCheckbox("NoWallSlow", {
		Text = "No Wall Slowdown",
		Default = false,
		Tooltip = "Keeps your speed while running or walking against a wall.",
		Callback = function(enabled)
			if Wall.conn then
				Wall.conn:Disconnect()
				Wall.conn = nil
			end
			wallRestore()
			if not enabled then
				return
			end

			Wall.conn = runService.Heartbeat:Connect(function()
				local character = playersService.LocalPlayer.Character
				local root = character and character:FindFirstChild("HumanoidRootPart")
				local humanoid = character and character:FindFirstChildOfClass("Humanoid")
				if not (root and humanoid) or humanoid.Health <= 0 then
					if Wall.active then
						wallRestore()
					end
					return
				end

				local moving = humanoid.MoveDirection.Magnitude > 0.1
				if moving and touchingWall(character, root, humanoid) then
					wallApply(character)
					local multipliers = workspace:FindFirstChild("SpeedMultipliers", true)
					if multipliers then
						for _, child in ipairs(multipliers:GetChildren()) do
							local name = child.Name:lower()
							if child:IsA("NumberValue") and (name:find("wall") or name:find("slide") or name:find("friction")) and child.Value < 1 then
								child.Value = 1
							end
						end
					end
				elseif Wall.active then
					wallRestore()
				end
			end)
		end,
	})

	-- Disconnect everything this block created
	table.insert(Host.cleanup, function()
		disableDirMovementEnabled = false
		if Wall.conn then
			Wall.conn:Disconnect()
			Wall.conn = nil
		end
		wallRestore()
		if disableDirSpeedConn then
			disableDirSpeedConn:Disconnect()
			disableDirSpeedConn = nil
		end
		if disableDirMovConn then
			disableDirMovConn:Disconnect()
			disableDirMovConn = nil
		end
		if disableDirMovRehookConn then
			disableDirMovRehookConn:Disconnect()
			disableDirMovRehookConn = nil
		end
	end)
end

-- Hitbox Expander + settings (Vex lines 7302-7525)
do
	local v18 = PlayerTab:AddRightTabbox("locate-fixed")
	local Hitbox = v18:AddTab("Hitbox")
	local Settings6 = v18:AddTab("Settings")
	local flag5 = false
	local n4 = 50
	local str = "Look"
	local str2 = "HumanoidRootPart"
	local n5 = 0
	local n6 = 1
	local connection9 = nil
	local connection10 = nil
	local RunService3 = runService
	local localPlayer9 = playersService.LocalPlayer
	local ReplicatedStorage6 = replicatedStorage
	local remoteEvent2 = nil

	task.spawn(function()
		remoteEvent2 = ReplicatedStorage6:WaitForChild("Modules", 10):WaitForChild("Network", 10):WaitForChild("Network", 10):WaitForChild("RemoteEvent", 10)
	end)

	local tbl7 = {
		Slash = true,
		Dagger = true,
		Charge = true,
		Punch = true,
		PlasmaBeam = true,
		Shoot = true,
		Behead = true,
		GashingWound = true,
		CorruptNature = true,
		WalkspeedOverride = true,
		Stab = true,
		VoidRush = true,
		Nova = true,
		MassInfection = true,
		Entanglement = true,
		["Carving Slash"] = true,
		Axe = true,
	}

	local function fn20(arg)
		local character2 = localPlayer9.Character
		if not character2 then
			return
		end
		local humanoidRootPart3 = character2:FindFirstChild("HumanoidRootPart")
		if not humanoidRootPart3 then
			return
		end
		local assemblyLinearVelocity = humanoidRootPart3.AssemblyLinearVelocity
		local unit

		if str == "Nearest Survivor" then
			local v19 = nil
			local huge = math.huge
			local players = workspace:FindFirstChild("Players")
			local survivors = players and workspace.Players:FindFirstChild("Survivors")

			if survivors then
				for i, child in ipairs(survivors:GetChildren()) do
					local humanoidRootPart4 = child:FindFirstChild("HumanoidRootPart")
					local humanoid2 = child:FindFirstChildOfClass("Humanoid")

					if humanoidRootPart4 and humanoid2 and humanoid2.Health > 0 then
						local magnitude = (humanoidRootPart4.Position - humanoidRootPart3.Position).Magnitude

						if magnitude < huge then
							huge = magnitude
							v19 = child
						end
					end
				end
			end

			if v19 then
				local v20 = v19:FindFirstChild(str2)
				local humanoidRootPart4 = v20 or v19:FindFirstChild("HumanoidRootPart")
				local position = humanoidRootPart4.Position
				local n7 = position

				if n5 > 0 then
					n7 = position + humanoidRootPart4.AssemblyLinearVelocity * (n5 / 100)
				end

				unit = (n7 - humanoidRootPart3.Position).Unit
			else
				unit = humanoidRootPart3.CFrame.LookVector
			end
		else
			unit = humanoidRootPart3.CFrame.LookVector
		end

		humanoidRootPart3.AssemblyLinearVelocity = assemblyLinearVelocity + unit * (arg * n6)
		RunService3.RenderStepped:Wait()

		if humanoidRootPart3 and humanoidRootPart3.Parent then
			humanoidRootPart3.AssemblyLinearVelocity = assemblyLinearVelocity
		end
	end

	local function fn21()
		if connection9 then
			return
		end

		connection9 = remoteEvent2.OnClientEvent:Connect(function(arg, arg2)
			if not flag5 then
				return
			end

			if arg ~= "UseActorAbility" then
				return
			end

			if typeof(arg2) ~= "table" or not arg2[1] then
				return
			end
			local str3

			if typeof(arg2[1]) == "buffer" then
				str3 = buffer.tostring(arg2[1]):sub(6):gsub("%z", "")
			else
				str3 = tostring(arg2[1]):gsub("\"", "")
			end

			if not tbl7[str3] then
				return
			end

			if connection10 then
				connection10:Disconnect()
				connection10 = nil
			end

			local now = os.clock()

			connection10 = RunService3.Heartbeat:Connect(function()
				if os.clock() - now >= 1.5 then
					connection10:Disconnect()
					connection10 = nil
					return
				end

				fn20(n4)
			end)
		end)
	end

	local function fn22()
		if connection9 then
			connection9:Disconnect()
			connection9 = nil
		end

		if connection10 then
			connection10:Disconnect()
			connection10 = nil
		end
	end

	Hitbox:AddCheckbox("vx_hbExpander", {
		Text = "Hitbox Expander",
		Default = false,
		Callback = function(arg)
			flag5 = arg

			if arg then
				fn21()
			else
				fn22()
			end
		end,
	})

	Hitbox:AddSlider("vx_hbStuds", {
		Text = "Hitbox Studs",
		Min = 0,
		Max = 500,
		Default = 50,
		Rounding = 0,
		Callback = function(arg)
			n4 = tonumber(arg)
		end,
	})

	Settings6:AddDropdown("vx_hbLungeDir", {
		Text = "Lunge Direction",
		Values = {"Look", "Nearest Survivor"},
		Default = "Look",
		Callback = function(arg)
			str = arg
		end,
	})

	Settings6:AddDropdown("vx_hbTargetPart", {
		Text = "Target Part",
		Values = {"HumanoidRootPart", "Head", "Torso"},
		Default = "HumanoidRootPart",
		Callback = function(arg)
			str2 = arg
		end,
	})

	Settings6:AddSlider("vx_hbPrediction", {
		Text = "Hitbox Prediction",
		Min = 0,
		Max = 100,
		Default = 0,
		Rounding = 0,
		Callback = function(arg)
			n5 = tonumber(arg)
		end,
	})

	Settings6:AddSlider("vx_hbStrength", {
		Text = "Hitbox Strength",
		Min = 0.5,
		Max = 3,
		Default = 1,
		Rounding = 2,
		Callback = function(arg)
			n6 = tonumber(arg)
		end,
	})

	-- Stop the remote listener and the lunge loop
	table.insert(Host.cleanup, function()
		flag5 = false
		fn22()
	end)
end

-- Noclip: Killer Doors + Walls (Vex lines 16072-16210)
do
	local Noclip = PlayerTab:AddLeftGroupbox("Noclip")

	-- Replaces Vex's getgenv().VX_KillerDoorsEnabled and _G.nokia globals
	local killerDoorsEnabled = false
	local noclipWallsEnabled = false

	-- Original collision values, so turning this off never changes what the game set.
	local doorOriginals = setmetatable({}, { __mode = "k" })

	local function setDoors(noclip)
		pcall(function()
			local map = workspace:FindFirstChild("Map")
			if not map then
				return
			end

			if noclip then
				for _, folder in ipairs(map:GetDescendants()) do
					if folder.Name == "KillerDoors" then
						for _, descendant in ipairs(folder:GetDescendants()) do
							if descendant:IsA("BasePart") then
								if not doorOriginals[descendant] then
									doorOriginals[descendant] = { descendant.CanCollide, descendant.CanQuery }
								end
								descendant.CanCollide = false
							end
						end
					end
				end
				return
			end

			for part, original in pairs(doorOriginals) do
				if part.Parent then
					part.CanCollide = original[1]
				end
				doorOriginals[part] = nil
			end
		end)
	end

	Noclip:AddCheckbox("vx_noclipKillerDoors", {
		Text = "Noclip Killer Doors",
		Default = false,
		Callback = function(enabled)
			killerDoorsEnabled = enabled
			setDoors(enabled)

			if enabled then
				task.spawn(function()
					while killerDoorsEnabled do
						setDoors(true)
						task.wait(0.4)
					end
				end)
			end
		end,
	})

	Noclip:AddCheckbox("vx_noclipWalls", {
		Text = "Noclip Walls",
		Default = false,
		Callback = function(nokia)
			noclipWallsEnabled = nokia
			local tbl6 = {}

			task.spawn(function()
				local localPlayer, v25, v26, v27, v28, v29, v30, v31, v32, v33, v34, v35, n4
				n4 = 1

				while true do
					if n4 == 1 then
						localPlayer = game:GetService("Players").LocalPlayer
						n4 = 2
					elseif n4 == 2 then
						if task.wait() then
							n4 = 3
						else
							n4 = 14
						end
					elseif n4 == 3 then
						if noclipWallsEnabled then
							n4 = 4
						else
							n4 = 9
						end
					elseif n4 == 4 then
						if localPlayer.Character then
							n4 = 5
						else
							n4 = 2
						end
					elseif n4 == 5 then
						v25, v26, v27 = ipairs(localPlayer.Character:GetChildren())
						v28 = v27
						n4 = 6
					elseif n4 == 6 then
						v29, v30 = v25(v26, v28)

						if v29 == nil then
							n4 = 2
						else
							n4 = 7
						end
					elseif n4 == 7 then
						v28 = v29

						if v30:IsA("BasePart") and v30.CanCollide == true then
							n4 = 8
						else
							n4 = 6
						end
					elseif n4 == 8 then
						tbl6[v30] = true
						v30.CanCollide = false
						n4 = 6
					elseif n4 == 9 then
						v31, v32, v33 = pairs(tbl6)
						v34 = v33
						n4 = 10
					elseif n4 == 10 then
						v35 = v31(v32, v34)

						if v35 == nil then
							n4 = 13
						else
							n4 = 11
						end
					elseif n4 == 11 then
						v34 = v35

						if v35 and v35.Parent then
							n4 = 12
						else
							n4 = 10
						end
					elseif n4 == 12 then
						v35.CanCollide = true
						n4 = 10
					elseif n4 == 13 then
						tbl6 = {}
						n4 = 14
					elseif n4 == 14 then
						return
					end
				end
			end)
		end,
	})

	-- Stop both loops; the wall loop restores collisions on its next frame, doors are restored here
	table.insert(Host.cleanup, function()
		killerDoorsEnabled = false
		noclipWallsEnabled = false
		setDoors(false)
	end)
end

-- Device Spoofer (Vex lines 16422-16456)
do
	local Spoofer = GeneralTab:AddRightGroupbox("Device Spoofer")
	local Network = nil

	pcall(function()
		if replicatedStorage:FindFirstChild("Modules") and replicatedStorage.Modules:FindFirstChild("Network") then
			Network = Host.require(replicatedStorage.Modules.Network.Network)
		elseif replicatedStorage:FindFirstChild("Network") then
			Network = require(replicatedStorage.Network)
		end
	end)

	local v25 = nil

	local function fn50(arg)
		if Network then
			pcall(function()
				Network:FireServerConnection("SetDevice", "REMOTE_EVENT", arg)
			end)
		end
	end

	Spoofer:AddDropdown("vx_deviceSpoofer", {
		Text = "Device Spoofer",
		Values = {"Console", "Mobile", "PC", "Unknown"},
		Default = nil,
		Callback = function(arg)
			local str = arg == "Unknown" and "Idk" or arg
			v25 = str
			fn50(v25)
		end,
	})
end

end

-- Module: coreA.
local function coreAModule(...)
local Host = ...
local windUI = Host.Lib
local require = Host.require

-- Track every thread this module spawns so unload can cancel them.
local realTask = task
local trackedThreads = setmetatable({}, { __mode = "k" })
local task = setmetatable({
	spawn = function(fn, ...)
		local thread = realTask.spawn(fn, ...)
		trackedThreads[thread] = true
		return thread
	end,
	delay = function(sec, fn, ...)
		local thread = realTask.delay(sec, fn, ...)
		trackedThreads[thread] = true
		return thread
	end,
}, { __index = realTask })
local function notify(title, content, dur)
    pcall(function() windUI:Notify({Title = tostring(title or "CSFeat"), Content = tostring(content or ""), Duration = tonumber(dur) or 3}) end)
end

-- ------------------------------------------------------------
-- Config (JSON persistence)
-- ------------------------------------------------------------
local CFG_FOLDER = "YukiSaken"
local CFG_FILE = "YukiSaken/Features.json"
local CfgData = {}
do
    pcall(function()
        if readfile and isfile and isfile(CFG_FILE) then
            local raw = readfile(CFG_FILE)
            if type(raw) == "string" and #raw > 2 then
                local dec = game:GetService("HttpService"):JSONDecode(raw)
                if type(dec) == "table" then CfgData = dec end
            end
        end
    end)
end
local CfgSaveQueued = false
local function CfgFlush()
    CfgSaveQueued = false
    pcall(function()
        if writefile then
            if isfolder and makefolder and not isfolder(CFG_FOLDER) then pcall(makefolder, CFG_FOLDER) end
            writefile(CFG_FILE, game:GetService("HttpService"):JSONEncode(CfgData))
        end
    end)
end
function CfgSet(key, val)
    CfgData[key] = val
    if not CfgSaveQueued then
        CfgSaveQueued = true
        task.delay(0.2, CfgFlush)
    end
end
function CfgGet(key, default)
    local v = CfgData[key]
    if v == nil then return default end
    return v
end
function CfgReset()
    CfgData = {}
    CfgFlush()
end


Players = game:GetService("Players")
RunService = game:GetService("RunService")
ReplicatedStorage = game:GetService("ReplicatedStorage")
Workspace = game:GetService("Workspace")
UserInputService = game:GetService("UserInputService")
Lighting = game:GetService("Lighting")
TweenService = game:GetService("TweenService")
Stats = game:GetService("Stats")
TextChatService = game:GetService("TextChatService")
VirtualInputManager = game:GetService("VirtualInputManager")
lp = Players.LocalPlayer
Camera = Workspace.CurrentCamera
local PlayersFolder = Workspace:WaitForChild("Players", 30)
local KillersFolder = PlayersFolder and PlayersFolder:WaitForChild("Killers", 10) or Instance.new("Folder")
local SurvivorsFolder = PlayersFolder and PlayersFolder:WaitForChild("Survivors", 10) or Instance.new("Folder")
local PlayerControls = nil
pcall(function() local pm = lp.PlayerScripts:WaitForChild("PlayerModule", 5); if pm then PlayerControls = pm:GetControls() end end)
local SprintModule = nil
pcall(function()
    local s = ReplicatedStorage:FindFirstChild("Systems"); local c = s and s:FindFirstChild("Character")
    local g = c and c:FindFirstChild("Game"); local sp = g and g:FindFirstChild("Sprinting")
    if sp then SprintModule = require(sp) end
end)
local NetworkModule = nil
local testRemote = nil
do
    local m = ReplicatedStorage:FindFirstChild("Modules"); local nf = m and m:FindFirstChild("Network")
    local ni = nf and nf:FindFirstChild("Network")
    if ni then
        local ok, mod = pcall(require, ni)
        if ok and mod then NetworkModule = mod; testRemote = mod.RemoteEvent or ni:FindFirstChild("RemoteEvent") else Host.mute("[CSFeat] Network load failed: " .. tostring(mod)) end
    end
end
if NetworkModule then pcall(function() NetworkModule:FireServerConnection("SetDevice", "REMOTE_EVENT", "PC") end) end
lp.CharacterAdded:Connect(function() task.wait(1); if NetworkModule then pcall(function() NetworkModule:FireServerConnection("SetDevice", "REMOTE_EVENT", "PC") end) end end)
local Effects_Subspace, Effects_Blindness, Effects_Glitched, Effects_Stunned
do
    local m = ReplicatedStorage:FindFirstChild("Modules"); local sc = m and m:FindFirstChild("Schematics")
    local se = sc and sc:FindFirstChild("StatusEffects")
    if se then
        local sub = se:FindFirstChild("SurvivorExclusive"); local k = se:FindFirstChild("KillerExclusive")
        Effects_Subspace = sub and sub:FindFirstChild("Subspaced")
        Effects_Blindness = se:FindFirstChild("Blindness")
        Effects_Glitched = k and k:FindFirstChild("Glitched")
        Effects_Stunned = se:FindFirstChild("Stunned")
    end
end
local VeeronicaConfig, VeeronicaBehavior
pcall(function()
    local a = ReplicatedStorage:FindFirstChild("Assets"); local s = a and a:FindFirstChild("Survivors")
    local v = s and s:FindFirstChild("Veeronica")
    VeeronicaConfig = v and require(v:FindFirstChild("Config"))
    VeeronicaBehavior = v and v:FindFirstChild("Behavior")
end)
Host.mute("[CSFeat] Environment ready")


-- ============================================================
-- [ 2.0]
-- ============================================================
local Forsaken = {RoundGenerators = {}}

local function GetGameMap()
    local m = workspace:FindFirstChild('Map'); local ig = m and m:FindFirstChild('Ingame')
    return ig and ig:FindFirstChild('Map')
end
local function UpdateGenerators()
    local gm = GetGameMap(); if not gm then Forsaken.RoundGenerators = {}; return end
    local g = {}
    for _, o in ipairs(gm:GetChildren()) do if o.Name == "Generator" then table.insert(g, o) end end
    Forsaken.RoundGenerators = g
end
task.spawn(function() while true do task.wait(0.5); UpdateGenerators() end end)

local espEnabled = {Generator=false, Killer=false, Survivor=false, Item=false, Gear=false, Cooldown=false, OutlineOnly=false, NoOutline=false}
local espColors = {Generator=Color3.fromRGB(221,51,255), Killer=Color3.fromRGB(255,0,0), Survivor=Color3.fromRGB(0,0,255), Item=Color3.fromRGB(0,255,255), Gear=Color3.fromRGB(255,165,0)}
local espCache = {}

local function RemoveESP(m)
    local d = espCache[m]
    if d then
        pcall(function() if d.hl then d.hl:Destroy() end end)
        pcall(function() if d.bb then d.bb:Destroy() end end)
        espCache[m] = nil
    end
end

local hlFolder = Instance.new("Folder")
hlFolder.Name = "CSFeatHLStore"
pcall(function() hlFolder.Parent = Workspace end)

local function ensureHighlight(hl, m)
    if not hl then return end
    if hl.Parent ~= hlFolder then
        if not hlFolder.Parent then pcall(function() hlFolder.Parent = Workspace end) end
        pcall(function() hl.Parent = hlFolder end)
    end
    if hl.Adornee ~= m then pcall(function() hl.Adornee = m end) end
    if not hl.Enabled then hl.Enabled = true end
end

local function CreateESP(m, c, tf, customRoot)
    if not m or not m.Parent then return nil end
    local cached = espCache[m]
    if cached then
        if cached.hl then
            if cached.hl.Parent ~= nil then
                cached.hl.FillColor = c; cached.hl.OutlineColor = c
                ensureHighlight(cached.hl, m)
            else
                local nh = Instance.new("Highlight")
                nh.Name = "CSFeat_ESP_HL"; nh.Adornee = m
                nh.FillColor = c; nh.OutlineColor = c
                nh.FillTransparency = espEnabled.OutlineOnly and 1 or 0.7
                nh.OutlineTransparency = espEnabled.NoOutline and 1 or 0
                nh.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                nh.Parent = hlFolder
                cached.hl = nh
            end
        end
        if cached.bb and not cached.bb.Parent and cached.root and cached.root.Parent then
            pcall(function() cached.bb.Parent = cached.root end)
        end
        return cached
    end
    local ok, d = pcall(function()
        local hl = Instance.new("Highlight")
        hl.Name = "CSFeat_ESP_HL"; hl.Adornee = m
        hl.FillColor = c; hl.OutlineColor = c
        hl.FillTransparency = espEnabled.OutlineOnly and 1 or 0.7
        hl.OutlineTransparency = espEnabled.NoOutline and 1 or 0
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; hl.Parent = hlFolder
        local r = customRoot or m:FindFirstChild("HumanoidRootPart")
            or m:FindFirstChild("ItemRoot")
            or m:FindFirstChild("Main")
            or m.PrimaryPart
            or (m:IsA("BasePart") and m)
            or m:FindFirstChildWhichIsA("BasePart", true)
        local bb, lbl = nil, nil
        if r then
            bb = Instance.new("BillboardGui")
            bb.Name = "CSFeat_ESP_BB"; bb.Adornee = r
            bb.Size = UDim2.new(0, 220, 0, 30); bb.StudsOffset = Vector3.new(0, 3, 0)
            bb.AlwaysOnTop = true; bb.Parent = r
            lbl = Instance.new("TextLabel", bb)
            lbl.Size = UDim2.new(1,0,1,0); lbl.BackgroundTransparency = 1
            lbl.TextColor3 = c; lbl.TextStrokeTransparency = 0
            lbl.TextStrokeColor3 = Color3.fromRGB(0,0,0); lbl.TextSize = 12
            lbl.Font = Enum.Font.GothamBold
        end
        return {hl = hl, bb = bb, lbl = lbl, textFunc = tf, color = c, root = r}
    end)
    if ok and d then espCache[m] = d; return d end
    return nil
end

local gearCache = {}
local function isGearPrompt(prompt)
    if not prompt:IsA("ProximityPrompt") then return false end
    local action = (prompt.ActionText or ""):lower()
    local obj = (prompt.ObjectText or ""):lower()
    return action:find("gear") or obj:find("gear")
end

local function registerGear(prompt)
    if not isGearPrompt(prompt) then return end
    local part = prompt.Parent
    if part and part:IsA("Attachment") then part = part.Parent end
    if part and part:IsA("BasePart") then
        local model = part:FindFirstAncestorOfClass("Model") or part
        gearCache[model] = {part = part, prompt = prompt}
    end
end

workspace.DescendantAdded:Connect(function(inst)
    if inst:IsA("ProximityPrompt") then task.defer(registerGear, inst) end
end)

task.spawn(function()
    for _, inst in ipairs(workspace:GetDescendants()) do
        if inst:IsA("ProximityPrompt") then registerGear(inst) end
    end
end)

-- Fallback: register gear by model name (covers prompts whose text isn't "gear")
task.spawn(function()
    while true do
        task.wait(2.0)
        if espEnabled.Gear then
            pcall(function()
                local map = Workspace:FindFirstChild("Map")
                if map then
                    for _, o in ipairs(map:GetDescendants()) do
                        if o:IsA("Model") and (o.Name:lower():find("gear")) then
                            local part = o:FindFirstChildWhichIsA("BasePart", true)
                            if part and not gearCache[o] then
                                gearCache[o] = {part = part, prompt = nil}
                            end
                        end
                    end
                end
            end)
        end
    end
end)

task.spawn(function()
    while true do
        task.wait(0.8)
        pcall(function()
            for m, _ in pairs(espCache) do if not m or not m.Parent then RemoveESP(m) end end
        end)
        local am = {}

        if espEnabled.Generator then
            pcall(function()
                for _, g in ipairs(Forsaken.RoundGenerators) do
                    if g and g.Parent and g:FindFirstChild("Main") then
                        am[g] = {color = espColors.Generator, text = function()
                            local p = g:FindFirstChild("Progress") and g.Progress.Value or 0
                            return string.format("Generator %d%%", p)
                        end}
                    end
                end
            end)
        end

        local pf = workspace:FindFirstChild("Players")
        if pf then
            local kf = pf:FindFirstChild("Killers"); local sf = pf:FindFirstChild("Survivors")
            if kf and espEnabled.Killer then
                pcall(function()
                    for _, m in ipairs(kf:GetChildren()) do
                        if m:IsA("Model") and m ~= lp.Character then
                            am[m] = {color = espColors.Killer, text = function()
                                local h = m:FindFirstChildOfClass("Humanoid")
                                return m.Name .. (h and string.format(" HP:%d", math.floor(h.Health)) or "")
                            end}
                        end
                    end
                end)
            end
            if sf and espEnabled.Survivor then
                pcall(function()
                    for _, m in ipairs(sf:GetChildren()) do
                        if m:IsA("Model") and m ~= lp.Character then
                            am[m] = {color = espColors.Survivor, text = function()
                                local h = m:FindFirstChildOfClass("Humanoid")
                                return m.Name .. (h and string.format(" HP:%d", math.floor(h.Health)) or "")
                            end}
                        end
                    end
                end)
            end
        end

        if espEnabled.Item then
            pcall(function()
                local map = workspace:FindFirstChild("Map"); local seen = {}
                local function check(o)
                    if seen[o] then return end
                    if not (o:IsA("Model") or o:IsA("Tool")) then return end
                    local n = o.Name:lower()
                    if n:find("medkit") or n:find("bloxy") or n:find("cola") then
                        seen[o] = true
                        am[o] = {color = espColors.Item, text = function()
                            local nn = o.Name:lower()
                            if nn:find("medkit") then return "Medkit"
                            elseif nn:find("bloxy") or nn:find("cola") then return "Cola"
                            else return o.Name end
                        end}
                    end
                end
                if map then for _, o in ipairs(map:GetDescendants()) do check(o) end end
                for _, o in ipairs(workspace:GetChildren()) do check(o) end
            end)
        end

        if espEnabled.Gear then
            pcall(function()
                for model, data in pairs(gearCache) do
                    if not model.Parent or not data.part.Parent then
                        gearCache[model] = nil
                        RemoveESP(model)
                    else
                        am[model] = {color = espColors.Gear, text = function() return "Gear" end, customRoot = data.part}
                    end
                end
            end)
        end

        pcall(function()
            for m, i in pairs(am) do
                local d = CreateESP(m, i.color, i.text, i.customRoot)
                if d then
                    if d.hl then
                        d.hl.FillColor = i.color; d.hl.OutlineColor = i.color
                        d.hl.FillTransparency = espEnabled.OutlineOnly and 1 or 0.7
                        d.hl.OutlineTransparency = espEnabled.NoOutline and 1 or 0
                    end
                    if d.lbl then d.lbl.TextColor3 = i.color; pcall(function() d.lbl.Text = i.text() end) end
                end
            end
            for m, _ in pairs(espCache) do if not am[m] then RemoveESP(m) end end
        end)
    end
end)

local skillAnimMap = {["72722244508749"]={Name="Block", CD=8}, ["96959123077498"]={Name="Slash", CD=1}}
local cooldownCache = {}
local function ShowCooldownOnKiller(km, sn, cd)
    if not km or not km.Parent then return end
    local r = km:FindFirstChild("HumanoidRootPart"); if not r then return end
    local ck = km.Name .. "_" .. sn
    if cooldownCache[ck] then cooldownCache[ck].endTime = tick() + cd; return end
    local bb = Instance.new("BillboardGui")
    bb.Name = "CSFeat_CD_BB"; bb.Adornee = r
    bb.Size = UDim2.new(0, 180, 0, 40); bb.StudsOffset = Vector3.new(0, 5, 0)
    bb.AlwaysOnTop = true; bb.Parent = r
    local lbl = Instance.new("TextLabel", bb)
    lbl.Size = UDim2.new(1,0,1,0); lbl.BackgroundTransparency = 1
    lbl.TextColor3 = Color3.fromRGB(255,255,0); lbl.TextStrokeTransparency = 0
    lbl.TextStrokeColor3 = Color3.fromRGB(0,0,0); lbl.TextSize = 14; lbl.Font = Enum.Font.GothamBold
    lbl.Text = sn .. " CD: " .. string.format("%.1f", cd) .. "s"
    cooldownCache[ck] = {bb = bb, lbl = lbl, endTime = tick() + cd}
end
local function TrackKillerCooldown(km)
    if not km or not km:IsA("Model") then return end
    local h = km:WaitForChild("Humanoid", 5); if not h then return end
    local a = h:WaitForChild("Animator", 5); if not a then return end
    a.AnimationPlayed:Connect(function(t)
        if not espEnabled.Cooldown then return end
        local aid = t.Animation and tostring(t.Animation.AnimationId):match("%d+")
        if aid and skillAnimMap[aid] then ShowCooldownOnKiller(km, skillAnimMap[aid].Name, skillAnimMap[aid].CD) end
    end)
end
KillersFolder.ChildAdded:Connect(function(k) if k:IsA("Model") and k:GetAttribute("Username") then TrackKillerCooldown(k) end end)
for _, k in ipairs(KillersFolder:GetChildren()) do if k:IsA("Model") and k:GetAttribute("Username") then TrackKillerCooldown(k) end end
task.spawn(function()
    while true do
        task.wait(0.1)
        if espEnabled.Cooldown then
            for k, d in pairs(cooldownCache) do
                if d.bb and d.bb.Parent then
                    local rm = d.endTime - tick()
                    if rm <= 0 then pcall(function() d.bb:Destroy() end); cooldownCache[k] = nil
                    else d.lbl.Text = d.lbl.Text:gsub("CD: [%d%.]+s", "CD: " .. string.format("%.1f", rm) .. "s") end
                else cooldownCache[k] = nil end
            end
        end
    end
end)

local veeronicaAutoTrick = false
local veeronicaControl = false
local revealTrajectory = false
local stunSpy = false
local function pressSpace()
    VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.Space, false, game); task.wait()
    VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
end

task.spawn(function()
    while true do
        task.wait(0.3)
        if veeronicaAutoTrick then
            local c = lp.Character
            if c and c.Name == "Veeronica" and VeeronicaBehavior then
                local hl = VeeronicaBehavior:FindFirstChild("Highlight")
                if hl and hl.Adornee == c then pressSpace() end
            end
        end
    end
end)

task.spawn(function()
    while true do
        task.wait(1.0)
        if VeeronicaConfig and veeronicaControl then pcall(function() VeeronicaConfig.Sk8TurnControl = 6.5 end) end
    end
end)

task.spawn(function()
    while true do
        task.wait(0.5)
        if stunSpy then
            for _, k in ipairs(KillersFolder:GetChildren()) do
                if k:IsA("Model") then
                    local is = k:GetAttribute("IsStunned"); local r = k:FindFirstChild("HumanoidRootPart")
                    if is and r then
                        if not k:FindFirstChild("CSFeat_StunBB") then
                            local bb = Instance.new("BillboardGui")
                            bb.Name = "CSFeat_StunBB"; bb.Adornee = r
                            bb.Size = UDim2.new(0, 200, 0, 30); bb.StudsOffset = Vector3.new(0, 4, 0)
                            bb.AlwaysOnTop = true; bb.Parent = k
                            local l = Instance.new("TextLabel", bb)
                            l.Size = UDim2.new(1,0,1,0); l.BackgroundTransparency = 1
                            l.TextColor3 = Color3.fromRGB(255,80,80); l.TextStrokeTransparency = 0
                            l.TextStrokeColor3 = Color3.fromRGB(0,0,0); l.TextSize = 14
                            l.Font = Enum.Font.GothamBold; l.Text = "Killer Stunned"
                        end
                    else
                        local bb = k:FindFirstChild("CSFeat_StunBB"); if bb then bb:Destroy() end
                    end
                end
            end
        end
    end
end)

local autoPickupNearItems = false

task.spawn(function()
    while true do
        task.wait(1.0)
        if autoPickupNearItems and lp.Character then
            pcall(function()
                local r = lp.Character:FindFirstChild("HumanoidRootPart")
                if r then
                    local parts = workspace:GetPartBoundsInRadius(r.Position, 20)
                    for _, p in ipairs(parts) do
                        local pr = p:FindFirstChildOfClass("ProximityPrompt")
                        if pr then
                            local pn = p.Name:lower(); local ppn = p.Parent and p.Parent.Name:lower() or ""
                            local isMatch = pn:find("medkit") or pn:find("bloxy") or pn:find("cola")
                                or ppn:find("medkit") or ppn:find("bloxy") or ppn:find("cola")
                            if isMatch then pcall(function() fireproximityprompt(pr) end) end
                        end
                    end
                    for model, data in pairs(gearCache) do
                        if data.part and data.part.Parent then
                            if (data.part.Position - r.Position).Magnitude <= 20 then
                                pcall(function() fireproximityprompt(data.prompt) end)
                            end
                        end
                    end
                end
            end)
        end
    end
end)

local antiSubspace = false
local antiBlindness = false
local antiGlitched = false
local antiHallucinate = false
local anti007Clone = false
local antiBlindForce = false
local originalHooks = {}
local function hookEffect(m, fg)
    if not m then return end
    local k = tostring(m)
    if originalHooks[k] then return end
    pcall(function()
        if not m.Applied then return end
        local orig
        orig = hookfunction(m.Applied, newcclosure(function(...)
            if fg() then return end
            return orig(...)
        end))
        originalHooks[k] = orig
    end)
end
task.spawn(function()
    task.wait(3)
    if Effects_Subspace then hookEffect(Effects_Subspace, function() return antiSubspace end) end
    if Effects_Blindness then hookEffect(Effects_Blindness, function() return antiBlindness end) end
    if Effects_Glitched then hookEffect(Effects_Glitched, function() return antiGlitched end) end
    if Effects_Stunned then hookEffect(Effects_Stunned, function() return antiHallucinate end) end
end)
task.spawn(function()
    while true do
        task.wait(0.1)
        if antiBlindForce then
            pcall(function()
                for _, e in ipairs(Lighting:GetChildren()) do
                    if e:IsA("BlurEffect") or e:IsA("ColorCorrectionEffect") or e:IsA("DepthOfFieldEffect") or e:IsA("BloomEffect") then e.Enabled = false end
                end
            end)
            pcall(function()
                local c = workspace.CurrentCamera
                if c then
                    for _, e in ipairs(c:GetChildren()) do
                        if e:IsA("BlurEffect") or e:IsA("ColorCorrectionEffect") or e:IsA("DepthOfFieldEffect") or e:IsA("BloomEffect") then e.Enabled = false end
                    end
                end
            end)
        end
    end
end)

task.spawn(function()
    while true do
        task.wait(1.0)
        if anti007Clone then
            local m = workspace:FindFirstChild("Map"); local ig = m and m:FindFirstChild("Ingame")
            if ig then
                for _, o in ipairs(ig:GetChildren()) do
                    if o.Name == "007n7" and o:GetAttribute("Username") ~= lp.Name then o:Destroy() end
                end
            end
        end
    end
end)

local autoRemovePopups = false
local autoEscapeNosferatu = false
local autoNosferatuReel = false
local walkOverFootprint = false
local walkOverTrail = false
local walkOverPuddle = false
local showChat = false
local privacyBypass = false
task.spawn(function()
    while true do
        task.wait(0.5)
        if autoRemovePopups then
            local t = lp.PlayerGui:FindFirstChild("TemporaryUI")
            if t then for _, o in ipairs(t:GetChildren()) do if o.Name == "1x1x1x1Popup" then o:Destroy() end end end
        end
        if showChat then
            local c = TextChatService:FindFirstChildOfClass("ChatWindowConfiguration")
            if c then c.Enabled = true end
        end
    end
end)
local function NeedToEscapeOrReel()
    local u = lp.PlayerGui:FindFirstChild("TemporaryUI"); if not u then return false end
    local q = u:FindFirstChild("QTE")
    return q ~= nil and q:FindFirstChild('Zone3') == nil
end
local function onTempUI(child)
    if not (autoEscapeNosferatu or autoNosferatuReel) then return end
    if child.Name == "QTE" then
        task.spawn(function()
            if NeedToEscapeOrReel() then
                local ik = KillersFolder:FindFirstChild(lp.Name) ~= nil
                if (ik and autoNosferatuReel) or (not ik and autoEscapeNosferatu) then
                    local kn = ""
                    for _, k in ipairs(KillersFolder:GetChildren()) do if k:GetAttribute("Username") then kn = k:GetAttribute("Username"); break end end
                    local a = (ik and lp.Name or kn) .. "NosHookQTE"
                    if NetworkModule then NetworkModule:FireServerConnection(a, "REMOTE_EVENT", true) end
                end
            end
        end)
    end
end
task.spawn(function()
    local t = lp.PlayerGui:WaitForChild("TemporaryUI", 10)
    if t then t.ChildAdded:Connect(onTempUI) end
end)

task.spawn(function()
    while true do
        task.wait(1.0)
        if walkOverFootprint or walkOverTrail or walkOverPuddle then
            local m = workspace:FindFirstChild("Map"); local ig = m and m:FindFirstChild("Ingame")
            if ig then
                for _, o in ipairs(ig:GetChildren()) do
                    if walkOverFootprint and o.Name:find("Shadows") then
                        for _, p in ipairs(o:GetChildren()) do if p:IsA("BasePart") then p.CanTouch = false end end
                    end
                    if walkOverTrail and o.Name:find("JohnDoeTrail") then
                        for _, p in ipairs(o:GetChildren()) do if p:IsA("BasePart") then p.CanTouch = false end end
                    end
                    if walkOverPuddle and o.Name:find("Puddle") then
                        if o:IsA("BasePart") then o.CanTouch = false end
                    end
                end
            end
        end
    end
end)
local function ApplyPrivacyBypass(st)
    for _, p in ipairs(Players:GetPlayers()) do
        local pd = p:FindFirstChild("PlayerData"); local s = pd and pd:FindFirstChild("Settings")
        local pv = s and s:FindFirstChild("Privacy")
        if pv then
            for _, k in ipairs({"HideKillerWins","HidePlaytime","HideSurvivorWins"}) do
                local v = pv:FindFirstChild(k)
                if v then
                    if st then
                        if not v:GetAttribute("OriginalValue") then v:SetAttribute("OriginalValue", v.Value) end
                        v.Value = false
                    else
                        local o = v:GetAttribute("OriginalValue")
                        if o ~= nil then v.Value = o end
                    end
                end
            end
        end
    end
end

task.spawn(function() while true do task.wait(5); if privacyBypass then ApplyPrivacyBypass(true) end end end)



;(function()
-- ============================================================
-- CSFeat V4.2 :: reconstructed tail (UI wiring + ported features)
-- ============================================================

-- ------------------------------------------------------------
-- Shared helpers
-- ------------------------------------------------------------
local function fireRemoteAbility(bufStr)
    if testRemote then
        pcall(function() testRemote:FireServer("UseActorAbility", { buffer.fromstring(bufStr) }) end)
    end
end
local function fireRemoteCharge()
    fireRemoteAbility("\003\006\000\000\000Charge")
end
local function fireRemoteNova()
    fireRemoteAbility("\003\004\000\000\000Nova")
end
local function fireKillerAbility(name)
    if NetworkModule then
        pcall(function() NetworkModule:FireServerConnection("UseActorAbility", "REMOTE_EVENT", name) end)
    end
end
local function isLocalKiller()
    local ch = lp and lp.Character
    return ch ~= nil and ch.Parent ~= nil and ch.Parent.Name == "Killers"
end
local function isLocalSurvivorNow()
    local ch = lp and lp.Character
    return ch ~= nil and ch.Parent ~= nil and ch.Parent.Name == "Survivors"
end
local function nearestKillerRoot(maxDist)
    local ch = lp and lp.Character
    local my = ch and ch:FindFirstChild("HumanoidRootPart")
    if not my then return nil end
    local best, bestD = nil, maxDist or math.huge
    for _, k in ipairs(KillersFolder:GetChildren()) do
        if k:IsA("Model") then
            local r = k:FindFirstChild("HumanoidRootPart")
            if r then
                local d = (r.Position - my.Position).Magnitude
                if d <= bestD then bestD = d; best = r end
            end
        end
    end
    return best
end
local function nearestSurvivorRoot(maxDist)
    local ch = lp and lp.Character
    local my = ch and ch:FindFirstChild("HumanoidRootPart")
    if not my then return nil end
    local best, bestD = nil, maxDist or math.huge
    for _, s in ipairs(SurvivorsFolder:GetChildren()) do
        if s:IsA("Model") and s ~= ch then
            local r = s:FindFirstChild("HumanoidRootPart")
            if r then
                local d = (r.Position - my.Position).Magnitude
                if d <= bestD then bestD = d; best = r end
            end
        end
    end
    return best
end
local function facePosition(root, pos)
    if not root then return end
    local flat = Vector3.new(pos.X - root.Position.X, 0, pos.Z - root.Position.Z)
    if flat.Magnitude > 0.01 then
        root.CFrame = CFrame.lookAt(root.Position, Vector3.new(pos.X, root.Position.Y, pos.Z))
    end
end

-- ------------------------------------------------------------
-- [ESP] extended: Player Tags + Objects + Map Items + Projectiles
-- ------------------------------------------------------------
espEnabled.Tags = false
espEnabled.Objects = false
espEnabled.ObjItems = false
espEnabled.ObjTags = false
espEnabled.AzureRadius = false
espEnabled.MapItems = false
espEnabled.MapDist = false
espEnabled.Projectiles = false
espEnabled.Windup = false
espColors.Objects = Color3.fromRGB(255, 192, 203)
espColors.ObjItems = Color3.fromRGB(89, 0, 255)
espColors.AzureTrap = Color3.fromRGB(255, 30, 30)
espColors.Projectile = Color3.fromRGB(255, 60, 60)

local espTagOptions = {
    Name = true, Role = true, Health = true, Distance = true,
    Stamina = true, Velocity = true, Device = true, Abilities = true,
}
local function tagTextFor(m)
    local parts = {}
    if espTagOptions.Name then
        local nm = m:GetAttribute("Username") or m.Name
        parts[#parts + 1] = tostring(nm)
    end
    if espTagOptions.Role then
        local r = m:GetAttribute("CharacterName") or ""
        if r ~= "" then parts[#parts + 1] = "[" .. tostring(r) .. "]" end
    end
    local h = m:FindFirstChildOfClass("Humanoid")
    local r = m:FindFirstChild("HumanoidRootPart")
    if espTagOptions.Health and h then parts[#parts + 1] = "HP " .. math.floor(h.Health) end
    if espTagOptions.Distance and r and lp.Character then
        local my = lp.Character:FindFirstChild("HumanoidRootPart")
        if my then parts[#parts + 1] = string.format("%dm", math.floor((r.Position - my.Position).Magnitude)) end
    end
    if espTagOptions.Stamina and h then
        pcall(function()
            if SprintModule and type(SprintModule.Stamina) == "number" and type(SprintModule.MaxStamina) == "number" then
                parts[#parts + 1] = "ST " .. math.floor(SprintModule.Stamina / SprintModule.MaxStamina * 100) .. "%"
            end
        end)
    end
    if espTagOptions.Velocity and r then
        local v = r.AssemblyLinearVelocity
        parts[#parts + 1] = string.format("V %.0f", Vector3.new(v.X, 0, v.Z).Magnitude)
    end
    if espTagOptions.Device then
        local d = m:GetAttribute("Device") or "PC"
        parts[#parts + 1] = tostring(d)
    end
    return table.concat(parts, "  |  ")
end

-- Self-contained object ESP (own cache, independent of the main espCache)
local objEspCache = {}
local function objRemoveESP(m)
    local d = objEspCache[m]
    if d then
        pcall(function() if d.hl then d.hl:Destroy() end end)
        pcall(function() if d.bb then d.bb:Destroy() end end)
        objEspCache[m] = nil
    end
end
local function objCreateESP(m, color, textFunc)
    if not m or not m.Parent then return nil end
    local cached = objEspCache[m]
    if cached then
        if cached.hl then
            if cached.hl.Parent == nil then
                local nh = Instance.new("Highlight")
                nh.Name = "CSFeat_ObjHL"; nh.Adornee = m
                nh.FillTransparency = 0.55; nh.OutlineTransparency = 0
                nh.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                nh.Parent = hlFolder
                cached.hl = nh
            end
            cached.hl.FillColor = color; cached.hl.OutlineColor = color
            ensureHighlight(cached.hl, m)
        end
        if cached.lbl and textFunc then pcall(function() cached.lbl.Text = textFunc() end) end
        return cached
    end
    local ok, d = pcall(function()
        local hl = Instance.new("Highlight")
        hl.Name = "CSFeat_ObjHL"
        hl.Adornee = m
        hl.FillColor = color; hl.OutlineColor = color
        hl.FillTransparency = 0.55; hl.OutlineTransparency = 0
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        hl.Parent = hlFolder
        local root = m:FindFirstChild("HumanoidRootPart") or m:FindFirstChild("Main") or m.PrimaryPart
            or (m:IsA("BasePart") and m) or m:FindFirstChildWhichIsA("BasePart", true)
        local bb, lbl = nil, nil
        if root and textFunc then
            bb = Instance.new("BillboardGui")
            bb.Name = "CSFeat_ObjBB"; bb.Adornee = root
            bb.Size = UDim2.new(0, 220, 0, 24); bb.StudsOffset = Vector3.new(0, 2.5, 0)
            bb.AlwaysOnTop = true; bb.Parent = root
            lbl = Instance.new("TextLabel", bb)
            lbl.Size = UDim2.new(1, 0, 1, 0); lbl.BackgroundTransparency = 1
            lbl.TextColor3 = color; lbl.TextStrokeTransparency = 0
            lbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0); lbl.TextSize = 11; lbl.Font = Enum.Font.GothamBold
            lbl.Text = textFunc() or ""
        end
        return { hl = hl, bb = bb, lbl = lbl, color = color }
    end)
    if ok and d then objEspCache[m] = d; return d end
    return nil
end

local objFolder = Instance.new("Folder")
objFolder.Name = "CSFeatObjESP"
objFolder.Parent = Workspace

local projLinePool = {}
local projLineUsed = 0
local function getProjLine(i)
    local p = projLinePool[i]
    if not p then
        p = Instance.new("Part")
        p.Anchored = true; p.CanCollide = false; p.CanQuery = false; p.CanTouch = false; p.CastShadow = false
        p.Material = Enum.Material.Neon
        p.Parent = objFolder
        projLinePool[i] = p
    end
    return p
end
local function hideProjLines()
    for i = 1, projLineUsed do projLinePool[i].Transparency = 1 end
    projLineUsed = 0
end
local function placeProjLine(a, b, color)
    local mag = (b - a).Magnitude
    projLineUsed = projLineUsed + 1
    local p = getProjLine(projLineUsed)
    if mag < 0.05 then p.Transparency = 1; return end
    p.Size = Vector3.new(0.12, 0.12, mag)
    p.CFrame = CFrame.lookAt((a + b) / 2, b)
    p.Color = color
    p.Transparency = 0.2
end

local azureRadiusPart = nil
local function drawAzureRadius()
    if not espEnabled.AzureRadius then
        if azureRadiusPart then azureRadiusPart:Destroy(); azureRadiusPart = nil end
        return
    end
    local target = nil
    for _, k in ipairs(KillersFolder:GetChildren()) do
        if k:IsA("Model") and (k.Name == "Azure" or k:GetAttribute("CharacterName") == "Azure") then target = k end
    end
    if not target then
        if azureRadiusPart then azureRadiusPart:Destroy(); azureRadiusPart = nil end
        return
    end
    local r = target:FindFirstChild("HumanoidRootPart")
    if not r then return end
    if not azureRadiusPart then
        azureRadiusPart = Instance.new("Part")
        azureRadiusPart.Shape = Enum.PartType.Cylinder
        azureRadiusPart.Size = Vector3.new(0.1, 24, 24)
        azureRadiusPart.Color = espColors.AzureTrap
        azureRadiusPart.Material = Enum.Material.ForceField
        azureRadiusPart.Transparency = 0.6
        azureRadiusPart.Anchored = false; azureRadiusPart.CanCollide = false; azureRadiusPart.CanTouch = false; azureRadiusPart.CanQuery = false; azureRadiusPart.CastShadow = false; azureRadiusPart.Massless = true
        azureRadiusPart.Parent = r
        local w = Instance.new("WeldConstraint"); w.Part0 = r; w.Part1 = azureRadiusPart; w.Parent = azureRadiusPart
    end
end

local function scanObjects(am)
    local map = Workspace:FindFirstChild("Map")
    local roots = {}
    if map then roots[#roots + 1] = map end
    roots[#roots + 1] = Workspace
    local seen = {}
    for _, root in ipairs(roots) do
        for _, o in ipairs(root:GetDescendants()) do
            if seen[o] then continue end
            seen[o] = true
            if not (o:IsA("Model") or o:IsA("BasePart")) then continue end
            local n = o.Name:lower()
            local kind = nil
            if n:find("graffiti") or n:find("spray") then kind = "Graffiti"
            elseif n:find("taph") or n:find("trap") then kind = "Taph"
            elseif n:find("ritual") then kind = "Ritual"
            elseif n:find("builderman") then kind = "Builderman"
            elseif n:find("azure") then kind = "Azure"
            elseif espEnabled.ObjItems and (n:find("medkit") or n:find("bloxy") or n:find("cola") or n:find("gear")) then kind = "Item"
            end
            if kind then
                local model = o:IsA("Model") and o or o:FindFirstAncestorOfClass("Model") or o
                local col = (kind == "Item") and espColors.ObjItems or espColors.Objects
                am[model] = { color = col, text = espEnabled.ObjTags and (kind .. " (" .. o.Name .. ")") or nil }
            end
        end
    end
end

local mapItemNames = { graffiti = true, spray = true, fruit = true, fruits = true, candy = true, pumpkin = true }
local function scanMapItems(am)
    local map = Workspace:FindFirstChild("Map")
    if not map then return end
    for _, o in ipairs(map:GetDescendants()) do
        if o:IsA("Model") or o:IsA("BasePart") then
            local n = o.Name:lower()
            local kind = nil
            for k in pairs(mapItemNames) do
                if n:find(k) then kind = k; break end
            end
            if kind then
                local model = o:IsA("Model") and o or o:FindFirstAncestorOfClass("Model") or o
                am[model] = {
                    color = espColors.Item,
                    text = function()
                        local pos = model:IsA("BasePart") and model.Position or model:GetPivot().Position
                        local my = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
                        if espEnabled.MapDist and my then return o.Name .. " " .. string.format("%dm", math.floor((pos - my.Position).Magnitude)) end
                        return o.Name
                    end,
                }
            end
        end
    end
end

local function scanProjectiles()
    hideProjLines()
    if not espEnabled.Projectiles then return end
    local found = false
    pcall(function()
        local pr = ReplicatedStorage:FindFirstChild("Systems") and ReplicatedStorage.Systems:FindFirstChild("Player")
            and ReplicatedStorage.Systems.Player:FindFirstChild("Game")
            and ReplicatedStorage.Systems.Player.Game:FindFirstChild("ProjectileReplication")
        if not pr then return end
        local mod = require(pr)
        local live = mod and mod.Projectiles
        if type(live) ~= "table" then return end
        for _, p in pairs(live) do
            local mdl = p and p.Model
            if typeof(mdl) == "Instance" and mdl.Parent then
                local pos
                pcall(function() pos = mdl:IsA("BasePart") and mdl.Position or mdl:GetPivot().Position end)
                if pos then
                    local vel = (type(p.Velocity) == "Vector3") and p.Velocity or (mdl:IsA("BasePart") and mdl.AssemblyLinearVelocity or Vector3.zero)
                    placeProjLine(pos, pos + vel * 0.5, espColors.Projectile)
                    found = true
                end
            end
        end
    end)
    if found then return end
    -- Fallback: scan workspace for projectile-like parts/models
    pcall(function()
        local function tryObj(o)
            if o:IsA("BasePart") then
                local vel = o.AssemblyLinearVelocity
                if vel.Magnitude > 2 then
                    placeProjLine(o.Position, o.Position + vel * 0.5, espColors.Projectile)
                end
            elseif o:IsA("Model") then
                local p = o:FindFirstChildWhichIsA("BasePart", true)
                if p then
                    local vel = p.AssemblyLinearVelocity
                    if vel.Magnitude > 2 then
                        placeProjLine(p.Position, p.Position + vel * 0.5, espColors.Projectile)
                    end
                end
            end
        end
        local map = Workspace:FindFirstChild("Map")
        local roots = { map, Workspace }
        for _, root in ipairs(roots) do
            if root then
                for _, o in ipairs(root:GetChildren()) do
                    local n = o.Name:lower()
                    if n:find("projectile") or n:find("proj") or n:find("bullet") then
                        tryObj(o)
                    end
                end
            end
        end
    end)
end

-- Generic Cooldown ESP (attribute-based, robust: works for any ability)
local cdGenState = {}
task.spawn(function()
    while true do
        task.wait(0.2)
        if espEnabled.Cooldown then
            local kf = Workspace:FindFirstChild("Players") and Workspace.Players:FindFirstChild("Killers")
            if kf then
                for _, k in ipairs(kf:GetChildren()) do
                    if k:IsA("Model") then
                        local r = k:FindFirstChild("HumanoidRootPart")
                        if r then
                            local lastUsed = k:GetAttribute("AbilityLastUsed") or 0
                            local st = cdGenState[k]
                            if not st then
                                cdGenState[k] = {last = lastUsed, untilT = 0}
                            else
                                if lastUsed > st.last then
                                    st.untilT = tick() + 8
                                    st.last = lastUsed
                                end
                                local remain = st.untilT - tick()
                                if remain > 0 then
                                    local bb = r:FindFirstChild("CSFeat_GenCD_BB")
                                    if not bb then
                                        bb = Instance.new("BillboardGui")
                                        bb.Name = "CSFeat_GenCD_BB"
                                        bb.Size = UDim2.new(0, 180, 0, 40)
                                        bb.StudsOffset = Vector3.new(0, 5.5, 0)
                                        bb.AlwaysOnTop = true
                                        bb.Adornee = r
                                        bb.Parent = r
                                        local lbl = Instance.new("TextLabel")
                                        lbl.Size = UDim2.new(1, 0, 1, 0)
                                        lbl.BackgroundTransparency = 1
                                        lbl.TextColor3 = Color3.fromRGB(255, 255, 0)
                                        lbl.TextStrokeTransparency = 0
                                        lbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
                                        lbl.TextSize = 14
                                        lbl.Font = Enum.Font.GothamBold
                                        lbl.Parent = bb
                                    end
                                    local lbl = bb:FindFirstChildOfClass("TextLabel")
                                    if lbl then lbl.Text = string.format("CD: %.1fs", remain) end
                                else
                                    local bb = r:FindFirstChild("CSFeat_GenCD_BB")
                                    if bb then bb:Destroy() end
                                end
                            end
                        end
                    end
                end
            end
        else
            for k, _ in pairs(cdGenState) do
                local r = k:FindFirstChild("HumanoidRootPart")
                if r then
                    local bb = r:FindFirstChild("CSFeat_GenCD_BB")
                    if bb then bb:Destroy() end
                end
            end
        end
    end
end)

-- Object / map-item / azure / projectile apply loop
task.spawn(function()
    while true do
        task.wait(0.7)
        drawAzureRadius()
        scanProjectiles()
        local am = {}
        if espEnabled.Objects or espEnabled.ObjItems then scanObjects(am) end
        if espEnabled.MapItems then scanMapItems(am) end
        for m, i in pairs(am) do
            local d = objCreateESP(m, i.color, i.text)
            if d and d.hl then
                d.hl.FillColor = i.color; d.hl.OutlineColor = i.color
            end
            if d and d.lbl and i.text then
                pcall(function() d.lbl.Text = i.text end)
            end
        end
        for m in pairs(objEspCache) do
            if not am[m] then objRemoveESP(m) end
        end
    end
end)

-- Player tags: dedicated billboards (independent of player ESP)
local tagBoardCache = {}
task.spawn(function()
    while true do
        task.wait(0.4)
        if not espEnabled.Tags then
            for m, bb in pairs(tagBoardCache) do
                if bb and bb.Parent then bb:Destroy() end
                tagBoardCache[m] = nil
            end
            continue
        end
        local folders = {}
        local pf = Workspace:FindFirstChild("Players")
        if pf then
            local kf = pf:FindFirstChild("Killers")
            local sf = pf:FindFirstChild("Survivors")
            if kf then table.insert(folders, kf) end
            if sf then table.insert(folders, sf) end
        end
        local seen = {}
        for _, f in ipairs(folders) do
            for _, m in ipairs(f:GetChildren()) do
                if m:IsA("Model") then
                    local hrp = m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart
                    if hrp then
                        seen[m] = true
                        local bb = tagBoardCache[m]
                        if not bb or not bb.Parent then
                            bb = Instance.new("BillboardGui")
                            bb.Name = "CSFeat_TagBB"
                            bb.Size = UDim2.new(0, 240, 0, 44)
                            bb.StudsOffset = Vector3.new(0, 4, 0)
                            bb.AlwaysOnTop = true
                            bb.Adornee = hrp
                            bb.Parent = hrp
                            local lbl = Instance.new("TextLabel")
                            lbl.Size = UDim2.new(1, 0, 1, 0)
                            lbl.BackgroundTransparency = 1
                            lbl.TextColor3 = Color3.fromRGB(0, 255, 170)
                            lbl.TextStrokeTransparency = 0
                            lbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
                            lbl.TextSize = 12
                            lbl.Font = Enum.Font.GothamBold
                            lbl.Parent = bb
                            tagBoardCache[m] = bb
                        end
                        pcall(function()
                            local lbl = bb:FindFirstChildOfClass("TextLabel")
                            if lbl then lbl.Text = tagTextFor(m) end
                        end)
                    end
                end
            end
        end
        for m, bb in pairs(tagBoardCache) do
            if not seen[m] then
                if bb and bb.Parent then bb:Destroy() end
                tagBoardCache[m] = nil
            end
        end
    end
end)




-- Host tabs (YukiSaken)
local TabESP = Host.Tabs.ESP
local TabItems, TabAntiEffects, TabGeneral = Host.Tabs.Items, Host.Tabs.Anti, Host.Tabs.General
do
    local b = TabESP:AddLeftGroupbox("Character ESP", "eye")
    espEnabled.Killer = CfgGet("esp_killer", false)
    local killerToggle = b:AddToggle("esp_killer", {Text = "Killer ESP", Default = espEnabled.Killer, Callback = function(v) espEnabled.Killer = v; CfgSet("esp_killer", v) end})
    pcall(function()
        killerToggle:AddColorPicker("esp_killerColor", {Title = "Killer color", Default = espColors.Killer, Callback = function(color) espColors.Killer = color end})
    end)
    espEnabled.Survivor = CfgGet("esp_survivor", false)
    local survivorToggle = b:AddToggle("esp_survivor", {Text = "Survivor ESP", Default = espEnabled.Survivor, Callback = function(v) espEnabled.Survivor = v; CfgSet("esp_survivor", v) end})
    pcall(function()
        survivorToggle:AddColorPicker("esp_survivorColor", {Title = "Survivor color", Default = espColors.Survivor, Callback = function(color) espColors.Survivor = color end})
    end)
    espEnabled.Cooldown = CfgGet("esp_cooldown", false)
    b:AddToggle("esp_cooldown", {Text = "Cooldown ESP", Default = espEnabled.Cooldown, Callback = function(v) espEnabled.Cooldown = v; CfgSet("esp_cooldown", v) end})
    espEnabled.Tags = CfgGet("esp_tags", false)
    b:AddToggle("esp_tags", {Text = "Player Tags", Default = espEnabled.Tags, Callback = function(v) espEnabled.Tags = v; CfgSet("esp_tags", v) end})
end
do
    local b = TabItems:AddLeftGroupbox("Items", "package")
    autoPickupNearItems = CfgGet("it_pickup", autoPickupNearItems)
    b:AddToggle("it_pickup", {Text = "Auto Pickup Near Items", Default = autoPickupNearItems, Callback = function(v) autoPickupNearItems = v; CfgSet("it_pickup", v) end})
end
do
    local b = TabAntiEffects:AddLeftGroupbox("Anti Effects", "ban")
    antiSubspace = CfgGet("ae_subspace", false)
    b:AddToggle("ae_subspace", {Text = "Anti Subspace", Default = antiSubspace, Callback = function(v) antiSubspace = v; CfgSet("ae_subspace", v) end})
    antiBlindness = CfgGet("ae_blind", false)
    b:AddToggle("ae_blind", {Text = "Anti Blindness", Default = antiBlindness, Callback = function(v) antiBlindness = v; CfgSet("ae_blind", v) end})
    antiGlitched = CfgGet("ae_glitch", false)
    b:AddToggle("ae_glitch", {Text = "Anti Glitched", Default = antiGlitched, Callback = function(v) antiGlitched = v; CfgSet("ae_glitch", v) end})
    antiHallucinate = CfgGet("ae_halluc", false)
    b:AddToggle("ae_halluc", {Text = "Anti Hallucinate", Default = antiHallucinate, Callback = function(v) antiHallucinate = v; CfgSet("ae_halluc", v) end})
    anti007Clone = CfgGet("ae_007", false)
    b:AddToggle("ae_007", {Text = "Anti 007 Clone (007)", Default = anti007Clone, Callback = function(v) anti007Clone = v; CfgSet("ae_007", v) end})
    antiBlindForce = CfgGet("ae_blindforce", false)
    b:AddToggle("ae_blindforce", {Text = "Anti Blind Force", Default = antiBlindForce, Callback = function(v) antiBlindForce = v; CfgSet("ae_blindforce", v) end})
    autoRemovePopups = CfgGet("ae_popups", false)
    b:AddToggle("ae_popups", {Text = "Auto Remove Popups", Default = autoRemovePopups, Callback = function(v) autoRemovePopups = v; CfgSet("ae_popups", v) end})
    autoEscapeNosferatu = CfgGet("ae_escape", false)
    b:AddToggle("ae_escape", {Text = "Auto Escape Nosferatu", Default = autoEscapeNosferatu, Callback = function(v) autoEscapeNosferatu = v; CfgSet("ae_escape", v) end})
    autoNosferatuReel = CfgGet("ae_reel", false)
    b:AddToggle("ae_reel", {Text = "Auto Nosferatu Reel", Default = autoNosferatuReel, Callback = function(v) autoNosferatuReel = v; CfgSet("ae_reel", v) end})
end
do
    local b = TabGeneral:AddLeftGroupbox("General", "settings")
    showChat = CfgGet("gen_chat", false)
    b:AddToggle("gen_chat", {Text = "Show Chat", Default = showChat, Callback = function(v) showChat = v; CfgSet("gen_chat", v) end})
    privacyBypass = CfgGet("gen_privacy", false)
    b:AddToggle("gen_privacy", {Text = "Privacy Bypass", Default = privacyBypass, Callback = function(v) privacyBypass = v; CfgSet("gen_privacy", v) end})
    walkOverFootprint = CfgGet("gen_footprint", false)
    b:AddToggle("gen_footprint", {Text = "Walk Over Footprint", Default = walkOverFootprint, Callback = function(v) walkOverFootprint = v; CfgSet("gen_footprint", v) end})
    walkOverTrail = CfgGet("gen_trail", false)
    b:AddToggle("gen_trail", {Text = "Walk Over Trail", Default = walkOverTrail, Callback = function(v) walkOverTrail = v; CfgSet("gen_trail", v) end})
    walkOverPuddle = CfgGet("gen_puddle", false)
    b:AddToggle("gen_puddle", {Text = "Walk Over Puddle", Default = walkOverPuddle, Callback = function(v) walkOverPuddle = v; CfgSet("gen_puddle", v) end})
end
end)()

-- Cancel loops, unhook effects and destroy everything this module created.
table.insert(Host.cleanup, function()
	for thread in pairs(trackedThreads) do
		pcall(realTask.cancel, thread)
	end


	for _, effect in ipairs({ Effects_Subspace, Effects_Blindness, Effects_Glitched, Effects_Stunned }) do
		pcall(function() restorefunction(effect.Applied) end)
	end

	for _, root in ipairs({ workspace, lp.PlayerGui }) do
		for _, descendant in ipairs(root:GetDescendants()) do
			if descendant.Name:sub(1, 6) == "CSFeat" then
				pcall(function() descendant:Destroy() end)
			end
		end
	end
end)

end

-- Module: coreB.
local function coreBModule(...)
local Host = ...
local require = Host.require
-- LPH_NO_VIRTUALIZE: khi-obf(Lunar/LPH) danh-dau-ham-nhot-chay-native;
-- chua-obf/obf-khac: stub=no-op (mau-Catsaken)
if not LPH_OBFUSCATED then
	loadstring([[
		function LPH_NO_VIRTUALIZE(f) return f end;
	]])();
end

local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")
local workspaceService = game:GetService("Workspace")
local debris = game:GetService("Debris")
local tweenService = game:GetService("TweenService")
local httpService = game:GetService("HttpService")
local players = game:GetService("Players")
local userInputService = game:GetService("UserInputService")
local localPlayer = players.LocalPlayer
local waitForChild = localPlayer:WaitForChild("PlayerGui", 10)

_G.__CS_KILLED = nil
local __PLUS_GEN_ALIVE = true

local v2 = {}
local V2_FOLDER = "CSBlock"
local V2_FILE = "CSBlock/plus_config.json"

function v2.load()
  pcall(function()
    if isfile and readfile and isfile(V2_FILE) then
      local rawJson = readfile(V2_FILE)
      if type(rawJson) == "string" and #rawJson > 2 then
        local decoded = httpService:JSONDecode(rawJson)
        if type(decoded) == "table" then
          for k, val in pairs(decoded) do
            v2._data[k] = val
          end
        end
      end
    end
  end)
end

local v2SaveQueued = false
local function v2FlushSave()
  v2SaveQueued = false
  pcall(function()
    if writefile then
      if isfolder and makefolder and not isfolder(V2_FOLDER) then
        pcall(makefolder, V2_FOLDER)
      end
      local encoded = httpService:JSONEncode(v2._data)
      if type(encoded) == "string" then
        writefile(V2_FILE, encoded)
      end
    end
  end)
end
function v2.save(immediate)
  if immediate then
    v2FlushSave()
    return
  end
  if v2SaveQueued then return end
  v2SaveQueued = true
  task.delay(0.15, v2FlushSave)
end

function v2.get(key2, p1)
  local v7 = v2._data[key2]

  if v7 == nil then
    return p1
  end

  return v7
end

function v2.set(key3, p2)
  v2._data[key3] = p2
  v2.save()
end

v2._data = {}
v2.load()

local windUI = Host.Lib
local v1PRBLOCKWindow = Host.Window

if not windUI then
  rawset(_G, "__CS_BOOT_N", nil)
  Host.mute("[CS] UI failed to load - aborting boot safely")
  return
end

local CFG_UI = {}
local uiBoot = true
local oceanUI: { [string]: any } = { disposers = {}, visualBoxes = {}, visualCategory = "Characters", closed = false }
do
  local palettes = {
    ["Halloween Pumpkin"] = { "#FF7A1A", "#0D0914", "#181124", "#3D2647", "#FFF5EB", "#0E0A16", "#160F24", "#FFB067", "#1B122B" },
    ["Blood Moon"] = { "#FF526D", "#13090F", "#23121C", "#593044", "#FFF0F3", "#180B13", "#28121F", "#FFA0B1", "#311827" },
    ["Ocean Pop"] = { "#36CFFF", "#091522", "#132438", "#304A63", "#EDF5FF", "#07131E", "#0C1E2E", "#66DCFF", "#10263A" },
  }
  local targets = setmetatable({}, { __mode = "k" })
  oceanUI.colors = {}
  function oceanUI.tint(object, property, role)
    local properties = targets[object]
    if not properties then
      properties = {}
      targets[object] = properties
    end
    properties[property] = role
    return oceanUI.colors[role]
  end
  function oceanUI.setTheme(name)
    if oceanUI.closed then return end
    local palette = palettes[name]
    if not palette then return end
    for index, hex in ipairs(palette) do
      oceanUI.colors[index] = Color3.fromHex(hex)
    end
    for object, properties in pairs(targets) do
      pcall(function()
        for property, role in pairs(properties) do
          object[property] = oceanUI.colors[role]
        end
      end)
    end
  end
  oceanUI.setTheme("Halloween Pumpkin")
end

-- Ocean Pop: presentation state only; never persisted or used for gameplay.
function oceanUI.visible(gui)
  if oceanUI.closed or not __PLUS_GEN_ALIVE or _G.__CS_KILLED or windUI.Unloaded then return false end
  local cur = gui
  while cur do
    if cur:IsA("GuiObject") and not cur.Visible then return false end
    if cur:IsA("ScreenGui") then return cur.Enabled end
    cur = cur.Parent
  end
  return false
end

function oceanUI.watch(gui, changed)
  local conns, ancestry, stopped = {}, nil, false
  local stop
  local function clear()
    for _, c in ipairs(conns) do c:Disconnect() end
    table.clear(conns)
  end
  local function update()
    if not stopped then changed(oceanUI.visible(gui)) end
  end
  local function bind()
    clear()
    if stopped or oceanUI.closed then return end
    local cur = gui
    while cur do
      if cur:IsA("GuiObject") then
        conns[#conns + 1] = cur:GetPropertyChangedSignal("Visible"):Connect(update)
      elseif cur:IsA("ScreenGui") then
        conns[#conns + 1] = cur:GetPropertyChangedSignal("Enabled"):Connect(update)
      end
      cur = cur.Parent
    end
    update()
  end
  stop = function()
    if stopped then return end
    stopped = true
    clear()
    if ancestry then ancestry:Disconnect() end
    oceanUI.disposers[stop] = nil
    changed(false)
  end
  oceanUI.disposers[stop] = true
  ancestry = gui.AncestryChanged:Connect(bind)
  bind()
  return stop
end

function oceanUI.stop()
  if oceanUI.closed then return end
  oceanUI.closed = true
  for stop in pairs(oceanUI.disposers) do stop() end
end
windUI:OnUnload(oceanUI.stop)

function oceanUI.fitWindow()
  local camera = workspaceService.CurrentCamera
  if not camera then return end
  local scale = windUI.DPIScale or 1
  local available = camera.ViewportSize
  local frame = v1PRBLOCKWindow.MainFrame
  frame.Size = UDim2.fromOffset(math.min(800, math.max(480, (available.X - 64) / scale)), math.min(600, math.max(360, (available.Y - 96) / scale)))
  frame.Position = UDim2.fromScale(0.5, 0.5)
  v1PRBLOCKWindow:SetSidebarWidth(v1PRBLOCKWindow:GetSidebarWidth())
end
pcall(function()
  if windUI.UpdateColorsUsingRegistry then windUI:UpdateColorsUsingRegistry() end
end)
local blockTab = Host.Tabs.Autoblock
local combatTab = Host.Tabs.Autoblock
local survTab = Host.Tabs.Survivors
local killerTab = Host.Tabs.Killer
local staminaTab = Host.Tabs.Player


local autoBlock = v2.get("guestAutoBlockAudioOn", true)
local autoPunch = v2.get("guestAutoPunchOn", false)
local v8 = v2.get("guestVerifyFacingCheckOn", true)
local default = v2.get("guestShowVisionRange", false)

local circleRange = v2.get("guestCircleRange", 18.0)
local visionRange = v2.get("guestVisionRange", 13.5)
local visionAngle = v2.get("guestVisionAngle", 85)
local aimPunch = v2.get("guestAimPunchActive", false)
local punchPrediction = v2.get("guestPunchPrediction", 2.3)
local v10 = v2.get("guestAimPunchDuration", 0.5)
local v11 = v2.get("guestBlockCooldown", 0.35)
local blockDelay = v2.get("guestBlockDelay", 0)
local v12 = v2.get("guestAutoPunchDelay", 0.3)
local v17 = v2.get("noHDTCooldown", false)
a742pHitboxMode = v2.get("a742pHitboxMode", false)

local v32 = {
  ["87259391926321"] = true,
  ["140703210927645"] = true,
  ["136007065400978"] = true,
  ["129843313690921"] = true,
  ["86709774283672"] = true,
  ["108807732150251"] = true,
  ["138040001965654"] = true,
  ["86096387000557"] = true,
  ["81905101227053"] = true,
  ["127777649118195"] = true,
  ["99100240941590"] = true,
  ["92831180929659"] = true,
  ["112081768119093"] = true,
  ["117587689359268"] = true,
  ["91830732867282"] = true,
  ["91730605416216"] = true,
  ["100184164753080"] = true,
  ["108911997126897"] = true,
  ["138936949998619"] = true,
  ["116427323741607"] = true,
  ["72007882634344"] = true,
  ["91522546229765"] = true,
  ["111270184603402"] = true,
  ["82137285150006"] = true,
  ["119850211147676"] = true,
}

HDT_BLOCK_LOOKUP = {
  ["98105697395689"] = true, ["100926346851492"] = true, ["140671644163156"] = true,
  ["72182155407310"] = true, ["72722244508749"] = true, ["95802026624883"] = true,
  ["88557287105521"] = true, ["123548100869928"] = true, ["82605295530067"] = true,
  ["120748030255574"] = true, ["88287038085804"] = true, ["96959123077498"] = true,
  ["115706752305794"] = true, ["82036084568393"] = true, ["127040663332045"] = true,
  ["138407964761603"] = true, ["102517104852347"] = true, ["133292581373127"] = true,
  ["113899931890882"] = true, ["90970641235403"] = true,
}

rawset(_G, "GUEST_CHARGE_ANIMS", rawget(_G, "GUEST_CHARGE_ANIMS") or {})
do
  local harvestDone = false
  local function doGuestHarvest(force)
    if harvestDone and not force then return end
    pcall(function()
      local rs = game:GetService("ReplicatedStorage")
      local assets = rs:FindFirstChild("Assets")
      if not assets then return end

      local function extractAnimIds(val, outLookup)
        if type(val) == "string" or type(val) == "number" then
          local num = tostring(val):match("%d+")
          if num then outLookup[num] = true end
        elseif type(val) == "table" then
          for _, subv in pairs(val) do extractAnimIds(subv, outLookup) end
        elseif typeof(val) == "Instance" and val:IsA("Animation") then
          local num = tostring(val.AnimationId):match("%d+")
          if num then outLookup[num] = true end
        end
      end

      local GUEST_CHARGE_ANIMS = _G.GUEST_CHARGE_ANIMS
      local function harvest(cfgMod)
        if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
        local ok, mod = pcall(require, cfgMod)
        if not (ok and type(mod) == "table" and type(mod.Animations) == "table") then return end
        for k, v in pairs(mod.Animations) do
          local klow = tostring(k):lower()
          if k == "Block" or klow:find("block") then
            extractAnimIds(v, HDT_BLOCK_LOOKUP)
          elseif k:find("Punch") or k:find("Parry") or klow:find("punch") or klow:find("parry") then
            extractAnimIds(v, v32)
          elseif k:find("Charge") or k:find("Dash") or klow:find("charge") or klow:find("dash") then
            extractAnimIds(v, GUEST_CHARGE_ANIMS)
          end
        end
      end

      local surv = assets:FindFirstChild("Survivors")
      local guest = surv and surv:FindFirstChild("Guest1337")
      if guest and guest:FindFirstChild("Config") then harvest(guest.Config) end

      local skins = assets:FindFirstChild("Skins")
      local sSurv = skins and skins:FindFirstChild("Survivors")
      local gSkins = sSurv and sSurv:FindFirstChild("Guest1337")
      local skinChildren = gSkins and gSkins:GetChildren()
      if skinChildren then
        for _, c in ipairs(skinChildren) do
          if c:FindFirstChild("Config") then harvest(c.Config) end
        end
      end
      if surv and guest and skinChildren and #skinChildren > 0 then
        harvestDone = true
      end
    end)
  end
  doGuestHarvest()
  task.delay(1.5, function() if __PLUS_GEN_ALIVE and not _G.__CS_KILLED then doGuestHarvest() end end)
  task.delay(4, function() if __PLUS_GEN_ALIVE and not _G.__CS_KILLED then doGuestHarvest() end end)
  local harvestCharConn, harvestSkinConn
  local function bindSkinHarvest(chr)
    if harvestSkinConn then pcall(function() harvestSkinConn:Disconnect() end) harvestSkinConn = nil end
    if not chr then return end
    harvestSkinConn = chr:GetAttributeChangedSignal("SkinName"):Connect(function()
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
      task.delay(0.2, function()
        if __PLUS_GEN_ALIVE and not _G.__CS_KILLED then doGuestHarvest(true) end
      end)
    end)
  end
  local lp = game:GetService("Players").LocalPlayer
  if lp then
    harvestCharConn = lp.CharacterAdded:Connect(function(chr)
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
      task.delay(0.5, function()
        if __PLUS_GEN_ALIVE and not _G.__CS_KILLED then doGuestHarvest() end
      end)
      bindSkinHarvest(chr)
    end)
    if lp.Character then
      bindSkinHarvest(lp.Character)
    end
  end
  rawset(_G, "__CS_HARVEST_STOP", function()
    if harvestCharConn then pcall(function() harvestCharConn:Disconnect() end) harvestCharConn = nil end
    if harvestSkinConn then pcall(function() harvestSkinConn:Disconnect() end) harvestSkinConn = nil end
  end)
end

local v33 = false
local v34 = 0

local a724RotLocked = false
local a724RotLocks = {}
local function a724RotLock(hum, tag)
	a724RotLocks[tag or "default"] = true
	a724RotLocked = true
	hum = hum or (localPlayer.Character and localPlayer.Character:FindFirstChildOfClass("Humanoid"))
	if hum and hum.Parent then hum.AutoRotate = false end
end
local function a724RotUnlock(hum, tag)
	if tag then
		a724RotLocks[tag] = nil
	else
		table.clear(a724RotLocks)
	end
	if next(a724RotLocks) ~= nil then return end
	hum = hum or (localPlayer.Character and localPlayer.Character:FindFirstChildOfClass("Humanoid"))
	if not a724RotLocked and tag ~= nil then return end
	a724RotLocked = false
	if hum and hum.Parent then hum.AutoRotate = true end
end
local v36 = setmetatable({}, { __mode = "k" })
local v37 = 0
local remoteEvent = replicatedStorage.Modules.Network.Network:FindFirstChild("RemoteEvent")

if not remoteEvent then
  remoteEvent = replicatedStorage.Modules.Network.Network:WaitForChild("RemoteEvent", 10)
end

local function f3()
  if not remoteEvent then
    return
  end

  remoteEvent:FireServer("UseActorAbility", { [1] = buffer.fromstring("\3\5\0\0\0Block") })
end

local humanoid, v45, connect

local function a724AnimUnlock()
	a724RotLocks._aimTrack = nil
	if not v33 and not a724AimConn and not a724RotLocks["punch"] then return end
	v33 = false
	if a724AimConn then pcall(function() a724AimConn:Disconnect() end) a724AimConn = nil end
	a724RotUnlock(humanoid, "punch")
	walkSpeed3, jumpPower, autoRotate2 = nil, nil, nil
end

local hdtKeo = v2.get("guestHDTKeoThan", false)
local hdtSpeed = v2.get("guestHDTSpeed", 12)
local HDT_InProgress = false
local hdtCdPer = setmetatable({}, { __mode = "k" })
autoCharge = v2.get("guestAutoChargeOn", false)
chargeAim = v2.get("chargeAimOn", v2.get("guestChargeAimOn", false))
chargeMaxRange = v2.get("chargeMaxRangeVal", 20)

local stopHDTNow, startHDT
do
  local hdtActiveConn, hdtActiveBv, hdtActiveHum = nil, nil, nil
  stopHDTNow = function()
    HDT_InProgress = false
    if hdtActiveConn then
      local c0 = hdtActiveConn
      hdtActiveConn = nil
      pcall(function() c0:Disconnect() end)
    end
    if hdtActiveBv then
      local bv0 = hdtActiveBv
      hdtActiveBv = nil
      if bv0.Parent then pcall(function() bv0:Destroy() end) end
    end
    if hdtActiveHum or a724RotLocks["hdt"] then
      local h0 = hdtActiveHum
      hdtActiveHum = nil
      a724RotUnlock(h0, "hdt")
    end
  end
  startHDT = function(killerModel)
    if HDT_InProgress or not hdtKeo then return end
    local c = localPlayer.Character
    local hrp = c and c:FindFirstChild("HumanoidRootPart")
    local hum = c and c:FindFirstChildOfClass("Humanoid")
    local tr = killerModel and killerModel:FindFirstChild("HumanoidRootPart")
    if not (hrp and hum and tr) or hum.Health <= 0 then return end
    stopHDTNow()
    HDT_InProgress = true
    hdtActiveHum = hum
    if v2.get("a720Telemetry", false) then Host.mute("[CS] * HDT fired (pull " .. tostring(killerModel.Name) .. " | 0.8s)") end
    a724RotLock(hum, "hdt")
    hum.AutoRotate = false
    local bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(1e5, 0, 1e5)
    bv.P = 1e4
    bv.Velocity = Vector3.zero
    bv.Parent = hrp
    debris:AddItem(bv, 1.2)
    hdtActiveBv = bv
    local conn
    conn = runService.Heartbeat:Connect(function()
      if not hdtKeo or not HDT_InProgress
        or not (c and c.Parent and killerModel and killerModel.Parent) or (hum and hum.Health <= 0) then
        if conn then conn:Disconnect() end
        if hdtActiveConn == conn then hdtActiveConn = nil end
        if bv and bv.Parent then pcall(function() bv:Destroy() end) end
        if hdtActiveBv == bv then hdtActiveBv = nil end
        if hdtActiveHum == hum then hdtActiveHum = nil end
        a724RotUnlock(hum, "hdt")
        HDT_InProgress = false
        return
      end
      local t2 = killerModel:FindFirstChild("HumanoidRootPart")
      if not t2 then HDT_InProgress = false return end
      local off = t2.Position - hrp.Position
      local hz = Vector3.new(off.X, 0, off.Z)
      if hz.Magnitude > 0.01 then
        local dir = hz.Unit
        local spd = math.clamp(hdtSpeed, 5, 20)
        bv.Velocity = Vector3.new(dir.X * spd, 0, dir.Z * spd)
        hrp.CFrame = CFrame.lookAt(hrp.Position, Vector3.new(t2.Position.X, hrp.Position.Y, t2.Position.Z))
      else
        bv.Velocity = Vector3.zero
      end
      if off.Magnitude <= 2.0 then HDT_InProgress = false end
    end)
    hdtActiveConn = conn
    task.delay(math.clamp(tonumber(v2.get("guestHDTDuration", 0.6)) or 0.6, 0.1, 0.6), function() HDT_InProgress = false end)
  end
end

local function f4(character2)
  character2 = character2 or (localPlayer and localPlayer.Character)
  if connect then
    pcall(function() connect:Disconnect() end)
    connect = nil
  end
  if not (character2 and character2.Parent) then
    humanoid, v45 = nil, nil
    return
  end
  local findFirstChild = character2.FindFirstChild
  humanoid = character2:FindFirstChild("Humanoid")
  v45 = findFirstChild(character2, "HumanoidRootPart")

  if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
  if not (hdtKeo or autoPunch or aimPunch or chargeAim) then return end

  local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
  if not animator then return end

  connect = animator.AnimationPlayed:Connect(function(p3)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not (hdtKeo or autoPunch or aimPunch or chargeAim) then
      if connect then pcall(function() connect:Disconnect() end) connect = nil end
      return
    end
    local animId = p3.Animation and tostring(p3.Animation.AnimationId):match("%d+")
    local animName = (p3.Animation and p3.Animation.Name:lower()) or p3.Name:lower()

    -- 1. HDT Body Pull on Block (Frame 0, Zero-Delay) + AutoPunch Parry Window Arm
    local isBlock = (animId and HDT_BLOCK_LOOKUP[animId]) or animName:find("block")
    if isBlock and autoPunch and _G.__CS_PARRY_POKE then
      task.defer(_G.__CS_PARRY_POKE, "block-anim")
    end
    if hdtKeo and not HDT_InProgress and isBlock then
      if v2.get("a720Telemetry", false) then
        Host.mute("[CS] block-anim detected: " .. tostring(animId or animName) .. " (HDT trigger)")
      end
      local myRoot = v45 or (character2 and character2:FindFirstChild("HumanoidRootPart"))
      local pf = workspaceService:FindFirstChild("Players")
      local kf = pf and pf:FindFirstChild("Killers")
      local nearest, nd = nil, math.huge
      if kf and myRoot then
        for _, k in ipairs(kf:GetChildren()) do
          local kr = k:FindFirstChild("HumanoidRootPart")
          if kr and players:GetPlayerFromCharacter(k) then
            local d = (kr.Position - myRoot.Position).Magnitude
            if d < nd then nd, nearest = d, k end
          end
        end
      end
      if nearest then
        local nowc = os.clock()
        if not (hdtCdPer[nearest] and nowc - hdtCdPer[nearest] < 2.5) then
          hdtCdPer[nearest] = nowc
          task.spawn(function() startHDT(nearest) end)
        end
      end
    end

    -- 2. Aim Punch on Parry / Punch (Multi-anim support with Track protection)
    local isPunch = (animId and v32[animId]) or animName:find("punch") or animName:find("parry")
    if aimPunch and isPunch then
      v34 = tick()
      v33 = true
      if a724StartAimLoop then a724StartAimLoop() end
      a724RotLocks._aimTrack = p3
      pcall(function()
        p3.Ended:Once(function()
          if a724RotLocks._aimTrack == p3 then a724AnimUnlock() end
        end)
        p3.Stopped:Once(function()
          if a724RotLocks._aimTrack == p3 then a724AnimUnlock() end
        end)
      end)
    end

    -- 3. AutoCharge / ChargeAim (Immediate Frame 0 Activation via _G.CS_CHARGE)
    local gChargeLookup = _G.GUEST_CHARGE_ANIMS
    local isCharge = (animId and gChargeLookup and gChargeLookup[animId]) or animName:find("charge") or animName:find("dash")
    if isCharge and chargeAim and _G.CS_CHARGE and _G.CS_CHARGE.aim then
      task.spawn(function()
        pcall(_G.CS_CHARGE.aim, nil, "anim-charge")
      end)
    end
  end)
end

local function syncSurvivorCombatHooks()
  if not hdtKeo then
    stopHDTNow()
  end
  if not aimPunch then
    a724AnimUnlock()
  end
  if _G.__CS_AUTOPUNCH_SYNC then
    pcall(_G.__CS_AUTOPUNCH_SYNC)
  end
  if _G.CS_CHARGE and _G.CS_CHARGE.sync then
    pcall(_G.CS_CHARGE.sync)
  end
  if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not (hdtKeo or autoPunch or aimPunch or chargeAim) then
    if connect then
      pcall(function() connect:Disconnect() end)
      connect = nil
    end
  elseif not connect and localPlayer.Character then
    f4(localPlayer.Character)
  end
end

local function f7(p5)
  if not p5 then
    return nil
  else
    local queryHitbox = p5:FindFirstChild("QueryHitbox")

    if queryHitbox and queryHitbox:IsA("BasePart") then
      return queryHitbox
    end

    for index, value2 in ipairs(p5:GetChildren()) do
      local queryHitbox2 = value2:FindFirstChild("QueryHitbox")

      if queryHitbox2 and queryHitbox2:IsA("BasePart") then
        return queryHitbox2
      end
    end

    return nil
  end
end

local function makeSound()
  if not remoteEvent then
    return
  end

  remoteEvent:FireServer("UseActorAbility", { [1] = buffer.fromstring("\3\5\0\0\0Punch") })
end

local function f12()
  if (tick() - v37) < math.max(tonumber(v11) or 0.35, 1.2) then
    return false
  end
  local pg = (localPlayer and localPlayer:FindFirstChild("PlayerGui")) or waitForChild
  local mainUI = pg and pg:FindFirstChild("MainUI")
  if mainUI then
    local abilityContainer = mainUI:FindFirstChild("AbilityContainer")
    if abilityContainer then
      local block = abilityContainer:FindFirstChild("Block")
      if block then
        local cooldownTime = block:FindFirstChild("CooldownTime")
        if cooldownTime and cooldownTime:IsA("TextLabel") then
          local d2 = cooldownTime.Text:match("[%d%.]+")
          if d2 then
            local v52 = tonumber(d2)
            return not v52 or v52 <= 0
          end
          return true
        end
        return true
      end
    end
  end
  return (tick() - v37) >= 27.0
end

local function f14(p9)
  if not p9 then
    return nil
  else
    local v55 = f7(p9)

    if v55 then
      return v55.Position, v55
    else
      local humanoidRootPart = p9:FindFirstChild("HumanoidRootPart")

      if humanoidRootPart then
        return humanoidRootPart.Position, humanoidRootPart
      end

      return nil, nil
    end
  end
end

do
  local cachedChargeBtn, cachedChargeCdLabel = nil, nil
  local chargeAimConn = nil
  local chargeUiConn, chargeCharConn, chargeSmConn = nil, nil, nil
  local lastChargeAt = 0
  local chargeFireCount = 0
  local chargeDetachCount = 0
  local lastDetachReason = "none"

  local function resolveChargeUI()
    local pg = localPlayer and localPlayer:FindFirstChild("PlayerGui")
    local mu = pg and pg:FindFirstChild("MainUI")
    local ac = mu and mu:FindFirstChild("AbilityContainer")
    local chg = ac and ac:FindFirstChild("Charge")
    cachedChargeBtn = chg
    local cd = chg and chg:FindFirstChild("CooldownTime")
    cachedChargeCdLabel = (cd and cd:IsA("TextLabel")) and cd or nil
  end

  chargeReady = function()
    if not (cachedChargeCdLabel and cachedChargeCdLabel.Parent) then
      resolveChargeUI()
    end
    if not cachedChargeCdLabel then
      return true
    end
    local txt = cachedChargeCdLabel.Text
    return txt == "" or txt == "0"
  end

  local CHARGE_STEP_NAME = "CSChargeAim"

  local function stopChargeAim(reason)
    pcall(function() runService:UnbindFromRenderStep(CHARGE_STEP_NAME) end)
    local hadConn = (chargeAimConn ~= nil)
    if chargeAimConn then
      local oldConn = chargeAimConn
      chargeAimConn = nil
      pcall(function() oldConn:Disconnect() end)
      chargeDetachCount += 1
      lastDetachReason = tostring(reason or "stopped")
    end
    if hadConn or a724RotLocks["charge"] then
      pcall(function()
        local c = localPlayer.Character
        local hum = c and c:FindFirstChildOfClass("Humanoid")
        a724RotUnlock(hum, "charge")
        if hum then
          hum:Move(Vector3.zero)
        end
      end)
      if hadConn and v2.get("a720Telemetry", false) then
        Host.mute("[CS] * ChargeAim detached (" .. lastDetachReason .. ")")
      end
    end
  end

  local function findNearestKiller(maxDist)
    local c = localPlayer.Character
    local myHrp = c and c:FindFirstChild("HumanoidRootPart")
    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if not (myHrp and kf) then return nil end
    local bestK, bestD = nil, maxDist or 35
    for _, k in ipairs(kf:GetChildren()) do
      local kh = k:FindFirstChild("HumanoidRootPart")
      if kh then
        local d = (kh.Position - myHrp.Position).Magnitude
        if d <= bestD then
          bestD = d
          bestK = k
        end
      end
    end
    return bestK
  end

  local function startChargeAim(targetKiller, srcTag)
    if not chargeAim or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    local c = localPlayer.Character
    local myHrp = c and c:FindFirstChild("HumanoidRootPart")
    local hum = c and c:FindFirstChildOfClass("Humanoid")
    local target = (targetKiller and targetKiller.Parent and targetKiller:FindFirstChild("HumanoidRootPart")) and targetKiller or findNearestKiller((chargeMaxRange or 20) * 1.5)
    if not (c and myHrp and hum and target) or hum.Health <= 0 then return end

    pcall(function() runService:UnbindFromRenderStep(CHARGE_STEP_NAME) end)
    if chargeAimConn then
      local prev = chargeAimConn
      chargeAimConn = nil
      pcall(function() prev:Disconnect() end)
    end

    local startT = os.clock()
    local graceWindow = (srcTag == "anim-charge") and 0.65 or 0.45
    local sm = c:FindFirstChild("SpeedMultipliers")
    local sawMult = (sm and sm:FindFirstChild("Guest1337Charge") ~= nil) or false
    local lastMoveDir = nil
    a724RotLock(hum, "charge")

    -- Ghi de unbind ngay luc bat dau aim de giai phong gioi han 2 rad/s cua game goc
    pcall(function() runService:UnbindFromRenderStep("GuestCharging") end)

    -- Frame-0 Pre-Snap: be huong va khoa vector di chuyen ngay tai frame goi
    local kHrp0 = target:FindFirstChild("HumanoidRootPart")
    if kHrp0 then
      local flat0 = Vector3.new(kHrp0.Position.X - myHrp.Position.X, 0, kHrp0.Position.Z - myHrp.Position.Z)
      if flat0.Magnitude > 0.01 then
        lastMoveDir = flat0.Unit
        local lookAtPos0 = Vector3.new(kHrp0.Position.X, myHrp.Position.Y, kHrp0.Position.Z)
        myHrp.CFrame = CFrame.lookAt(myHrp.Position, lookAtPos0)
        hum:Move(lastMoveDir)
      end
    end

    if v2.get("a720Telemetry", false) then
      Host.mute("[CS] * ChargeAim locked -> " .. tostring(target.Name) .. " (" .. tostring(srcTag or "charge") .. ")")
    end

    local function chargeAimStep()
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not chargeAim then
        stopChargeAim("disabled")
        return
      end
      -- Unbind lien tuc moi frame de phong game re-bind lai
      pcall(function() runService:UnbindFromRenderStep("GuestCharging") end)

      local elapsed = os.clock() - startT
      if elapsed >= 1.25 then
        stopChargeAim("timeout-1.2s")
        return
      end
      if not (c and c.Parent and myHrp and myHrp.Parent and hum and hum.Health > 0) then
        stopChargeAim("char-invalid")
        return
      end
      sm = sm or c:FindFirstChild("SpeedMultipliers")
      local hasMult = (sm and sm:FindFirstChild("Guest1337Charge") ~= nil) or false
      if hasMult then
        sawMult = true
      elseif sawMult or elapsed > graceWindow then
        stopChargeAim("mult-ended")
        return
      end

      local kHrp = target and target.Parent and target:FindFirstChild("HumanoidRootPart")
      if not kHrp then
        stopChargeAim("target-lost")
        return
      end

      local offset = kHrp.Position - myHrp.Position
      if offset.Magnitude <= 3.5 then
        stopChargeAim("hit-3.5m")
        return
      end

      local kVel = kHrp.AssemblyLinearVelocity
      local flatVel = Vector3.new(kVel.X, 0, kVel.Z)
      local leadT = math.clamp(offset.Magnitude / 42, 0.02, 0.18)
      local aimPos = kHrp.Position + flatVel * leadT
      local flat = Vector3.new(aimPos.X - myHrp.Position.X, 0, aimPos.Z - myHrp.Position.Z)
      local flatDirect = Vector3.new(offset.X, 0, offset.Z)
      local moveDir = (flat.Magnitude > 0.01 and flat.Unit)
        or (flatDirect.Magnitude > 0.01 and flatDirect.Unit)
        or lastMoveDir
      if moveDir then
        lastMoveDir = moveDir
        a724RotLock(hum, "charge")
        pcall(function() myHrp.AssemblyAngularVelocity = Vector3.zero end)
        myHrp.CFrame = CFrame.lookAt(myHrp.Position, myHrp.Position + moveDir)
        hum:Move(moveDir)
      end
    end

    chargeAimConn = {
      Disconnect = function()
        pcall(function() runService:UnbindFromRenderStep(CHARGE_STEP_NAME) end)
      end,
    }
    pcall(function()
      runService:BindToRenderStep(CHARGE_STEP_NAME, Enum.RenderPriority.Character.Value + 25, chargeAimStep)
    end)
  end

  fireCharge = function(killerModel)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoCharge then return false end
    local nowT = os.clock()
    if nowT - lastChargeAt < 0.75 then return false end
    if not chargeReady() then return false end

    local c = localPlayer.Character
    local myHrp = c and c:FindFirstChild("HumanoidRootPart")
    local target = killerModel or findNearestKiller(chargeMaxRange or 20)
    local kHrp = target and target:FindFirstChild("HumanoidRootPart")
    if not (myHrp and kHrp) then return false end

    local dist = (kHrp.Position - myHrp.Position).Magnitude
    if dist > (chargeMaxRange or 20) then return false end

    lastChargeAt = nowT
    chargeFireCount += 1

    -- Pre-Snap Frame 0: Xoay thang mat va be huong chay truc dien vao Killer NGAY TRUOC KHI ban RemoteEvent
    local lookAtPos = Vector3.new(kHrp.Position.X, myHrp.Position.Y, kHrp.Position.Z)
    myHrp.CFrame = CFrame.lookAt(myHrp.Position, lookAtPos)
    local hum = c:FindFirstChildOfClass("Humanoid")
    if hum then
      a724RotLock(hum, "charge")
      hum:Move((lookAtPos - myHrp.Position).Unit)
    end
    pcall(function() runService:UnbindFromRenderStep("GuestCharging") end)

    if remoteEvent then
      remoteEvent:FireServer("UseActorAbility", { [1] = buffer.fromstring("\3\6\0\0\0Charge") })
    elseif cachedChargeBtn and firesignal then
      pcall(function() firesignal(cachedChargeBtn.MouseButton1Click) end)
    end

    if v2.get("a720Telemetry", false) then
      Host.mute(string.format("[CS] * AutoCharge fired -> %s (dist=%.1f <= %d)", tostring(target.Name), dist, chargeMaxRange or 20))
    end

    if chargeAim then
      startChargeAim(target, "auto-charge")
    else
      task.delay(0.85, function()
        if not chargeAimConn then
          a724RotUnlock(hum, "charge")
          if hum and hum.Parent then pcall(function() hum:Move(Vector3.zero) end) end
        end
      end)
    end
    return true
  end

  local chargeSmSeq, chargeSmThread = 0, nil
  local function clearChargeSm()
    chargeSmSeq += 1
    if chargeSmThread then
      local th = chargeSmThread
      chargeSmThread = nil
      if coroutine.running() ~= th then
        pcall(task.cancel, th)
      end
    end
    if chargeSmConn then
      local c = chargeSmConn
      chargeSmConn = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local function bindSpeedMultipliers(ch)
    clearChargeSm()
    if not ch or not chargeAim then return end
    local mySeq = chargeSmSeq
    chargeSmThread = task.spawn(function()
      local sm = ch:FindFirstChild("SpeedMultipliers") or ch:WaitForChild("SpeedMultipliers", 5)
      if chargeSmSeq ~= mySeq then return end
      chargeSmThread = nil
      if not (sm and ch.Parent and localPlayer.Character == ch and chargeAim and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
      if chargeSmConn then
        pcall(function() chargeSmConn:Disconnect() end)
        chargeSmConn = nil
      end
      local cAdded, cAnc
      cAdded = sm.ChildAdded:Connect(function(child)
        if child.Name == "Guest1337Charge" and chargeAim and not chargeAimConn then
          local nearK = findNearestKiller((chargeMaxRange or 20) * 1.5)
          if nearK then
            startChargeAim(nearK, "manual-charge")
          end
        end
      end)
      cAnc = sm.AncestryChanged:Connect(function(_, parent)
        if not parent and chargeSmSeq == mySeq then
          clearChargeSm()
        end
      end)
      chargeSmConn = {
        Disconnect = function()
          if cAdded then pcall(function() cAdded:Disconnect() end) cAdded = nil end
          if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
        end,
      }
    end)
  end

  local function syncChargeState()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then
      stopChargeAim("unload")
      if chargeUiConn then pcall(function() chargeUiConn:Disconnect() end) chargeUiConn = nil end
      if chargeCharConn then pcall(function() chargeCharConn:Disconnect() end) chargeCharConn = nil end
      clearChargeSm()
      cachedChargeBtn, cachedChargeCdLabel = nil, nil
      return
    end
    if not chargeAim then
      stopChargeAim("disabled")
      clearChargeSm()
    end
    if not (autoCharge or chargeAim) then
      if chargeUiConn then pcall(function() chargeUiConn:Disconnect() end) chargeUiConn = nil end
      if chargeCharConn then pcall(function() chargeCharConn:Disconnect() end) chargeCharConn = nil end
      clearChargeSm()
      cachedChargeBtn, cachedChargeCdLabel = nil, nil
      return
    end
    resolveChargeUI()
    if not chargeUiConn then
      local pg0 = (localPlayer and localPlayer:FindFirstChild("PlayerGui")) or waitForChild
      if pg0 then
        chargeUiConn = pg0.DescendantAdded:Connect(function(desc)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not (autoCharge or chargeAim) then return end
          if desc.Name == "Charge" and desc.Parent and desc.Parent.Name == "AbilityContainer" then
            task.defer(resolveChargeUI)
          end
        end)
      end
    end
    if not chargeCharConn then
      chargeCharConn = localPlayer.CharacterAdded:Connect(function(ch)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not (autoCharge or chargeAim) then return end
        stopChargeAim("respawn")
        cachedChargeBtn, cachedChargeCdLabel = nil, nil
        task.delay(0.5, function()
          if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and (autoCharge or chargeAim) then
            resolveChargeUI()
          end
        end)
        if chargeAim then
          bindSpeedMultipliers(ch)
        else
          clearChargeSm()
        end
      end)
    end
    if chargeAim and localPlayer.Character and not chargeSmConn and not chargeSmThread then
      bindSpeedMultipliers(localPlayer.Character)
    end
  end

  syncChargeState()
  if autoCharge or chargeAim then
    task.delay(1, function()
      if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and (autoCharge or chargeAim) then
        resolveChargeUI()
      end
    end)
  end

  rawset(_G, "CS_CHARGE", {
    ready = chargeReady,
    fire = fireCharge,
    aim = startChargeAim,
    stopAim = stopChargeAim,
    sync = syncChargeState,
    setAuto = function(v) autoCharge = (v == true) syncChargeState() end,
    setAim = function(v) chargeAim = (v == true) syncChargeState() end,
    status = function()
      return {
        autoCharge = autoCharge,
        chargeAim = chargeAim,
        chargeMaxRange = chargeMaxRange,
        ready = chargeReady(),
        aimActive = (chargeAimConn ~= nil),
        fires = chargeFireCount,
        detaches = chargeDetachCount,
        lastDetach = lastDetachReason,
        hasBtn = (cachedChargeBtn ~= nil),
        hasCdLabel = (cachedChargeCdLabel ~= nil),
      }
    end,
    stop = function()
      stopChargeAim("unload")
      if chargeUiConn then pcall(function() chargeUiConn:Disconnect() end) chargeUiConn = nil end
      if chargeCharConn then pcall(function() chargeCharConn:Disconnect() end) chargeCharConn = nil end
      clearChargeSm()
      cachedChargeBtn, cachedChargeCdLabel = nil, nil
    end,
  })
end

do
  local blkBuf = {}
  local function fmtMetric(v, pat)
    if type(v) == "number" then return string.format(pat, v) end
    return "-"
  end
  local function recBlkEvent(killer, outcome, dist, dot, spd, extraZ, curZ, extraX)
    if not v2.get("a720Telemetry", false) then return end
    local kName = (typeof(killer) == "Instance" and killer.Name) or tostring(killer or "?")
    local modeStr = a742pHitboxMode and "Hitbox" or "Cone"
    local detStr = a742oAnimM1 and "Anim" or "Sound"
    local line = string.format(
      "t=%.2f | %s | mode=%s | detect=%s | dist=%s | dot=%s | spd=%s | extraZ=%s | curZ=%s | extraX=%s | outcome=%s",
      os.clock(), kName, modeStr, detStr,
      fmtMetric(dist, "%.2f"), fmtMetric(dot, "%.2f"), fmtMetric(spd, "%.1f"),
      fmtMetric(extraZ, "%.2f"), fmtMetric(curZ, "%.2f"), fmtMetric(extraX, "%.2f"),
      tostring(outcome or "?")
    )
    if #blkBuf >= 5 then table.remove(blkBuf, 1) end
    blkBuf[#blkBuf + 1] = line
  end
  rawset(_G, "__CS_BLK_LOG", {
    rec = recBlkEvent,
    boxStep = function(bb, dist, curDot, spd, extraZ, extraX)
      if not v2.get("a720Telemetry", false) or not bb then return end
      if dist and (not bb.minDist or dist < bb.minDist) then bb.minDist = dist end
      if curDot and (not bb.minDot or curDot < bb.minDot) then bb.minDot = curDot end
      if spd then bb.lastSpd = spd end
      if extraZ and (not bb.maxExtraZ or math.abs(extraZ) > math.abs(bb.maxExtraZ)) then bb.maxExtraZ = extraZ end
      if extraX and (not bb.maxExtraX or extraX > bb.maxExtraX) then bb.maxExtraX = extraX end
    end,
    boxEnd = function(kb, bb, outcome)
      if not v2.get("a720Telemetry", false) then return end
      recBlkEvent(kb, outcome, bb and bb.minDist, bb and bb.minDot, bb and bb.lastSpd, bb and bb.maxExtraZ, bb and bb.curZ, bb and bb.maxExtraX)
    end,
    copy = function()
      if #blkBuf == 0 then return "" end
      return table.concat(blkBuf, "\n")
    end,
    clear = function()
      table.clear(blkBuf)
    end,
  })
end

-- Reaction delay per killer windup, in milliseconds.
local KILLER_WINDUPS = {
  { key = "slasher", label = "Slasher", ms = 200, names = { "slasher" } },
  { key = "c00lkidd", label = "c00lkidd", ms = 100, names = { "c00lkidd" } },
  { key = "johndoe", label = "John Doe", ms = 350, names = { "johndoe" } },
  { key = "noli", label = "Noli", ms = 350, names = { "noli" } },
  { key = "1x1x1x1", label = "1x1x1x1", ms = 400, names = { "1x1x1x1" } },
  { key = "sixer", label = "Guest 666 (Sixer)", ms = 300, names = { "sixer", "guest666" } },
  { key = "nosferatu", label = "Nosferatu", ms = 300, names = { "nosferatu" } },
  { key = "azure", label = "Azure", ms = 220, names = { "azure" } },
}
local killerDelayMs = {}
for _, info in ipairs(KILLER_WINDUPS) do
  killerDelayMs[info.key] = math.clamp(tonumber(v2.get("abWindup_" .. info.key, 0)) or 0, 0, info.ms)
end

---Delay in seconds for this killer, or nil when it has no windup entry.
local function getKillerDelay(kModel)
  local raw = tostring(kModel:GetAttribute("CharacterName") or kModel.Name):lower():gsub("[^%w]", "")
  for _, info in ipairs(KILLER_WINDUPS) do
    for _, name in ipairs(info.names) do
      if raw == name or raw:sub(1, #name) == name then
        return (killerDelayMs[info.key] or 0) / 1000
      end
    end
  end
  return nil
end

-- Anti bait filters: extra checks applied right before a block is committed.
local antiBait = {
  facing = v2.get("abBaitFacing", false) and true or false,
  facingAngle = math.clamp(tonumber(v2.get("abBaitFacingAngle", 70)) or 70, 20, 180),
  spin = v2.get("abBaitSpin", false) and true or false,
  spinLimit = math.clamp(tonumber(v2.get("abBaitSpinLimit", 200)) or 200, 90, 720),
  zExpand = v2.get("abBaitZ", false) and true or false,
  zExtra = math.clamp(tonumber(v2.get("abBaitZExtra", 4)) or 4, 0, 20),
  zWidth = math.clamp(tonumber(v2.get("abBaitZWidth", 9)) or 9, 3, 20),
  wall = v2.get("abBaitWall", false) and true or false,
  predict = v2.get("abBaitPredict", true) and true or false,
  humanize = math.clamp(tonumber(v2.get("abHumanize", 0)) or 0, 0, 120),
  miss = math.clamp(tonumber(v2.get("abMiss", 0)) or 0, 0, 40),
}
local baitYaw = setmetatable({}, { __mode = "k" })
local BAIT_SPIN_WINDOW = 0.5

-- Ping compensation: everything is tuned for the baseline ping, extra latency widens the checks.
local abPing = {
  on = v2.get("abPingOn", true) and true or false,
  base = math.clamp(tonumber(v2.get("abPingBase", 28)) or 28, 5, 200),
  gain = math.clamp(tonumber(v2.get("abPingGain", 100)) or 100, 25, 250),
  reach = v2.get("abPingReach", true) and true or false,
  smooth = 28,
  recent = {},
  clock = 0,
  seeded = false,
}

---Current effective ping in milliseconds (smoothed, leaning on recent spikes).
function abPing.ms()
  local peak = abPing.smooth
  for _, sample in ipairs(abPing.recent) do
    if sample.value > peak then
      peak = sample.value
    end
  end
  return abPing.smooth * 0.75 + peak * 0.25
end

---Seconds of latency above the baseline, scaled by the gain.
function abPing.extra()
  if not abPing.on then
    return 0
  end
  return math.max(0, abPing.ms() - abPing.base) / 1000 * (abPing.gain / 100)
end

---Extra studs the killer can cover while our block travels to the server.
function abPing.reachBonus(kHrp)
  if not (abPing.reach and kHrp) then
    return 0
  end
  local extra = abPing.extra()
  if extra <= 0 then
    return 0
  end
  local velocity = kHrp.AssemblyLinearVelocity
  local speed = math.sqrt(velocity.X * velocity.X + velocity.Z * velocity.Z)
  return math.clamp(math.max(speed, 14) * extra, 0, 9)
end

---Extra degrees of facing tolerance because the killer keeps turning meanwhile.
function abPing.angleBonus()
  if not abPing.reach then
    return 0
  end
  return math.clamp(abPing.extra() * 260, 0, 35)
end

abPing.conn = runService.Heartbeat:Connect(function()
  if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then
    return
  end
  local now = os.clock()
  if now - abPing.clock < 0.2 then
    return
  end
  abPing.clock = now

  local okPing, raw = pcall(function()
    return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
  end)
  if not (okPing and type(raw) == "number" and raw > 0) then
    return
  end
  raw = math.clamp(raw, 1, 600)
  if not abPing.seeded then
    abPing.smooth = raw
    abPing.seeded = true
  else
    -- Rise quickly, fall slowly.
    abPing.smooth = abPing.smooth + (raw - abPing.smooth) * (raw > abPing.smooth and 0.55 or 0.25)
  end

  table.insert(abPing.recent, { at = now, value = raw })
  while abPing.recent[1] and now - abPing.recent[1].at > 2 do
    table.remove(abPing.recent, 1)
  end
end)
table.insert(Host.cleanup, function()
  if abPing.conn then
    abPing.conn:Disconnect()
  end
end)

-- Hitbox Shake: the server-side body is moved into the killer M1 hitbox while your own screen keeps the real position.
abPing.shake = {
  on = v2.get("abHbShake", false) and true or false,
  mode = v2.get("abHbShakeMode", "Blatant"),
  duration = math.clamp(tonumber(v2.get("abHbShakeDur", 0.12)) or 0.12, 0.03, 0.6),
  maxMove = math.clamp(tonumber(v2.get("abHbShakeMove", 12)) or 12, 3, 25),
  width = math.clamp(tonumber(v2.get("abHbShakeWidth", 30)) or 30, 0, 100),
  active = false,
}

---Start a shake window against a killer. The moved pose is only replicated, never rendered locally.
function abPing.shakeStart(kModel, myHrp)
  local state = abPing.shake
  if not state.on or state.active or not abPing.resolveBox then
    return
  end
  local kHrp = kModel and kModel:FindFirstChild("HumanoidRootPart")
  if not (kHrp and myHrp and myHrp.Parent) then
    return
  end
  local okSpec, size, zoff = pcall(abPing.resolveBox, kModel)
  if not (okSpec and typeof(size) == "Vector3") then
    return
  end

  local legit = state.mode == "Legit"
  local maxMove = legit and math.min(state.maxMove, 6) or state.maxMove
  local duration = legit and math.min(state.duration, 0.15) or state.duration

  -- Where the body should be for a given real position and elapsed time.
  local function targetPoint(real, elapsed)
    local look = kHrp.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    flat = flat.Magnitude > 0.01 and flat.Unit or Vector3.new(0, 0, -1)
    local right = Vector3.new(flat.Z, 0, -flat.X)
    local center = kHrp.Position + flat * ((zoff or -1.2) + 2)

    if legit then
      -- Legit: only slide to the nearest edge of the hitbox, no sway.
      local rel = real - center
      local localX = math.clamp(rel:Dot(right), -size.X * 0.5 + 0.5, size.X * 0.5 - 0.5)
      local localZ = math.clamp(rel:Dot(flat), -size.Z * 0.5 + 0.5, size.Z * 0.5 - 0.5)
      local edge = center + right * localX + flat * localZ
      return Vector3.new(edge.X, real.Y, edge.Z)
    end

    local sway = math.sin(elapsed * 38) * size.X * 0.5 * (state.width / 100)
    return Vector3.new(center.X, real.Y, center.Z) + right * sway
  end

  local startCF = myHrp.CFrame
  if (targetPoint(startCF.Position, 0) - startCF.Position).Magnitude > maxMove then
    return
  end

  state.active = true
  state.counter = (state.counter or 0) + 1
  local bindName = "CSHitboxShake" .. state.counter
  local startedAt = os.clock()
  local real = nil
  local connection

  -- Runs before the camera and the render: put the real pose back so only the replicated one differs.
  local function restore()
    if real and myHrp.Parent then
      myHrp.CFrame = real
    end
    real = nil
  end

  local function finish()
    if connection then
      connection:Disconnect()
      connection = nil
    end
    pcall(function()
      runService:UnbindFromRenderStep(bindName)
    end)
    restore()
    state.active = false
  end
  state.finish = finish

  runService:BindToRenderStep(bindName, Enum.RenderPriority.First.Value, restore)
  connection = runService.Heartbeat:Connect(function()
    local elapsed = os.clock() - startedAt
    if not (__PLUS_GEN_ALIVE and state.on and elapsed < duration and myHrp.Parent and kHrp.Parent) then
      finish()
      return
    end

    real = myHrp.CFrame
    local point = targetPoint(real.Position, elapsed)
    if legit then
      point = real.Position:Lerp(point, math.clamp(elapsed / 0.05, 0, 1))
    end
    myHrp.CFrame = CFrame.new(point) * (real - real.Position)
  end)
end

table.insert(Host.cleanup, function()
  abPing.shake.on = false
  if abPing.shake.finish and abPing.shake.active then
    pcall(abPing.shake.finish)
  end
end)

-- Sample the killer yaw so a spin can be measured over a short window.
runService.Heartbeat:Connect(function()
  if not (antiBait.spin and __PLUS_GEN_ALIVE) or _G.__CS_KILLED then
    return
  end
  local folder = workspaceService:FindFirstChild("Players")
  folder = folder and folder:FindFirstChild("Killers")
  if not folder then
    return
  end
  local now = os.clock()
  for _, killer in ipairs(folder:GetChildren()) do
    local root = killer:FindFirstChild("HumanoidRootPart")
    if root then
      local look = root.CFrame.LookVector
      local yaw = math.atan2(look.X, look.Z)
      local data = baitYaw[killer]
      if not data then
        data = { list = {}, last = yaw }
        baitYaw[killer] = data
      end
      local delta = math.atan2(math.sin(yaw - data.last), math.cos(yaw - data.last))
      data.last = yaw
      table.insert(data.list, { t = now, d = math.abs(delta) })
      while #data.list > 0 and now - data.list[1].t > BAIT_SPIN_WINDOW do
        table.remove(data.list, 1)
      end
    end
  end
end)

---Total yaw the killer turned inside the sampling window, in degrees.
local function baitSpinAmount(killer)
  local data = baitYaw[killer]
  if not data then
    return 0
  end
  local total = 0
  for _, sample in ipairs(data.list) do
    total += sample.d
  end
  return math.deg(total)
end

---Run the enabled anti bait filters. Returns false and a reason when it is a bait.
---@param killer Model
---@param myHrp BasePart
local function antiBaitCheck(killer, myHrp)
  local kHrp = killer:FindFirstChild("HumanoidRootPart")
  if not (kHrp and myHrp) then
    return true
  end

  -- Predict the killer position by half the ping so the checks match the server view.
  local okPing, pingMs = pcall(function()
    return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
  end)
  local lead = (abPing.seeded and abPing.ms() or ((okPing and type(pingMs) == "number") and pingMs or 0))
  lead = math.clamp(lead, 0, 600) / 2000 + abPing.extra()
  local reachBonus = abPing.reachBonus(kHrp)
  local velocity = kHrp.AssemblyLinearVelocity
  local flatVelocity = Vector3.new(velocity.X, 0, velocity.Z)
  local kPos = kHrp.Position + flatVelocity * lead

  local offset = Vector3.new(myHrp.Position.X - kPos.X, 0, myHrp.Position.Z - kPos.Z)
  local dist = offset.Magnitude

  -- Never filter when the killer is basically on top of us.
  if dist < 4 then
    return true
  end

  local rawLook = kHrp.CFrame.LookVector
  local look = Vector3.new(rawLook.X, 0, rawLook.Z)
  look = look.Magnitude > 0.01 and look.Unit or Vector3.new(0, 0, -1)

  -- Predictive range: skip when the killer will still be far at the moment of the hit.
  if antiBait.predict and not a742pHitboxMode then
    local myVelocity = myHrp.AssemblyLinearVelocity
    local horizon = 0.15 + lead
    local kFuture = kPos + flatVelocity * horizon
    local myFuture = myHrp.Position + Vector3.new(myVelocity.X, 0, myVelocity.Z) * horizon
    local futureDist = Vector3.new(myFuture.X - kFuture.X, 0, myFuture.Z - kFuture.Z).Magnitude
    local limit = math.max(tonumber(circleRange) or 18.0, (tonumber(visionRange) or 13.5) + 1.0) + 5.0 + reachBonus
    if futureDist > limit then
      return false, "predict-range"
    end
  end

  if antiBait.facing and look:Dot(offset.Unit) < math.cos(math.rad(math.min(180, antiBait.facingAngle + abPing.angleBonus()))) then
    return false, "facing"
  end

  if antiBait.spin and baitSpinAmount(killer) > antiBait.spinLimit then
    return false, "spin"
  end

  if antiBait.zExpand then
    local forward = look:Dot(offset)
    local side = math.abs(Vector3.new(look.Z, 0, -look.X):Dot(offset))
    local lunge = math.max(0, flatVelocity:Dot(look)) * 0.12
    local reach = math.max(tonumber(visionRange) or 13.5, 2) + antiBait.zExtra + lunge + reachBonus
    if forward > reach or side > antiBait.zWidth then
      return false, "z-range"
    end
  end

  if antiBait.wall then
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.IgnoreWater = true
    params.RespectCanCollide = true
    local players = workspaceService:FindFirstChild("Players")
    params.FilterDescendantsInstances = players and { players } or { killer, myHrp.Parent }

    local origin = kHrp.Position
    local blockedCount = 0
    for _, height in ipairs({ 0, 2 }) do
      local target = myHrp.Position + Vector3.new(0, height, 0)
      if workspaceService:Raycast(origin, target - origin, params) then
        blockedCount += 1
      end
    end
    if blockedCount >= 2 then
      return false, "wall"
    end
  end

  return true
end

local lastBlockCommit = setmetatable({}, { __mode = "k" })

local function f17(p10)
  if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock then
    return
  end
  local function tryFallbackCharge(kModel)
    if autoCharge and chargeReady() then
      fireCharge(kModel)
    end
  end
  local function commitBlockAt(kModel, myHrp)
    local v89 = f14(kModel)
    if not v89 then
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.rec, kModel, "REJECT:no-pos")
      end
      return
    end
    local magnitude = (v89 - myHrp.Position).Magnitude
    if not a742pHitboxMode then
      local maxCommitR = math.max(tonumber(circleRange) or 18.0, (tonumber(visionRange) or 13.5) + 1.0) + 2.0 + abPing.reachBonus(kModel:FindFirstChild("HumanoidRootPart"))
      if magnitude > maxCommitR then
        if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.rec, kModel, "REJECT:commit-range", magnitude)
        end
        return
      end
    end
    -- Sound and animation cues can both fire for one swing, so ignore repeats.
    local nowCommit = os.clock()
    if nowCommit - (lastBlockCommit[kModel] or 0) < 0.25 then
      return
    end

    local passed, reason = antiBaitCheck(kModel, myHrp)
    if not passed then
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.rec, kModel, "REJECT:bait-" .. tostring(reason), magnitude)
      end
      return
    end

    lastBlockCommit[kModel] = nowCommit
    f3()
    v37 = tick()
    pcall(abPing.shakeStart, kModel, myHrp)
    if not a742pHitboxMode and v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
      pcall(_G.__CS_BLK_LOG.rec, kModel, "FIRED", magnitude)
    end
  end

  if not f12() then
    if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
      pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:cooldown")
    end
    tryFallbackCharge(p10)
    return
  end

  local character5 = localPlayer.Character
  local humanoidRootPart6 = character5 and character5:FindFirstChild("HumanoidRootPart")
  local hum5 = character5 and character5:FindFirstChildOfClass("Humanoid")

  if not (humanoidRootPart6 and humanoidRootPart6:IsDescendantOf(workspaceService) and hum5 and hum5.Health > 0) then
    if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
      pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:char-dead")
    end
    return
  end

  if not (p10 and p10.Parent and p10:IsDescendantOf(workspaceService) and p10:FindFirstChild("HumanoidRootPart")) then
    if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
      pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:killer-invalid")
    end
    return
  end

  -- Optional human-like miss chance.
  if antiBait.miss > 0 and abPing.extra() < 0.015 and math.random() * 100 < antiBait.miss then
    if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
      pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:miss-chance")
    end
    return
  end

  local effDelay = getKillerDelay(p10) or blockDelay or 0
  local lagExtra = abPing.extra()
  if effDelay > 0 then
    -- The remote needs half the round trip to arrive; extra ping over the baseline shortens the wait further.
    local pingMs = abPing.seeded and abPing.ms() or abPing.base
    effDelay = effDelay - math.min(abPing.base, pingMs) / 2000 - lagExtra
    effDelay = math.max(0, effDelay)
  end
  -- Random reaction jitter so the timing is never identical (never while lagging).
  if antiBait.humanize > 0 and lagExtra < 0.015 then
    local jitter = antiBait.humanize / 1000
    if effDelay > 0 then
      effDelay = math.max(0, effDelay + (math.random() * 2 - 1) * jitter)
    else
      effDelay = math.random() * jitter
    end
  end

  if effDelay <= 0 then
    commitBlockAt(p10, humanoidRootPart6)
  else
    task.delay(effDelay, function()
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock then
        return
      end
      local curChar = localPlayer.Character
      local curHrp = curChar and curChar:FindFirstChild("HumanoidRootPart")
      local curHum = curChar and curChar:FindFirstChildOfClass("Humanoid")
      if not (curChar and curChar == character5 and curHrp and curHrp:IsDescendantOf(workspaceService) and curHum and curHum.Health > 0) then
        if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:delay-char-dead")
        end
        return
      elseif not (p10 and p10.Parent and p10:IsDescendantOf(workspaceService) and p10:FindFirstChild("HumanoidRootPart")) then
        if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:delay-killer-invalid")
        end
        return
      elseif not f12() then
        if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.rec, p10, "REJECT:delay-cooldown")
        end
        tryFallbackCharge(p10)
        return
      else
        -- Cancel when the killer already left the zone while we waited.
        local lg = _G.__CS_BLK_LOG
        local kHrp = p10:FindFirstChild("HumanoidRootPart")
        if not a742pHitboxMode and lg and lg.evalCone and kHrp then
          local okEval, inCircle, inCone, closeCore = pcall(lg.evalCone, p10, kHrp, curChar, curHrp)
          if okEval and not (inCircle or inCone or closeCore) then
            return
          end
        end
        commitBlockAt(p10, curHrp)
      end
    end)
  end
end

-- HDT body pull: startHDT & variables relocated before f4 for proper lexical scoping

task.spawn(function()
  local cachedBtn, cachedName, cachedCd, cachedIcon
  local parryConns = {}
  local lastPunchAt = 0
  local transientWatcher = nil

  local function clearParryConns()
    for i = #parryConns, 1, -1 do
      local c = parryConns[i]
      parryConns[i] = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local function stopTransientWatcher()
    if transientWatcher then
      pcall(function() transientWatcher:Disconnect() end)
      transientWatcher = nil
    end
  end

  local function isYellowColor(col)
    if typeof(col) ~= "Color3" then return false end
    return col.R >= 0.75 and col.G >= 0.55 and col.B <= 0.45 and (col.R - col.B) >= 0.35
  end

  local function isParryState()
    if not (cachedBtn and cachedBtn.Parent and cachedName and cachedCd) then return false end
    local cdTxt = cachedCd.Text
    if cdTxt ~= "" and cdTxt ~= "0" and cdTxt ~= "0.0" then return false end
    if cachedBtn:GetAttribute("Parry") == true or cachedName:GetAttribute("Parry") == true then
      return true
    end
    if cachedBtn:IsA("GuiButton") or cachedBtn:IsA("GuiObject") then
      if isYellowColor(cachedBtn.BackgroundColor3) then return true end
      if cachedBtn:IsA("ImageButton") and isYellowColor(cachedBtn.ImageColor3) then return true end
    end
    if cachedIcon and cachedIcon.Parent and cachedIcon:IsA("ImageLabel") then
      if isYellowColor(cachedIcon.ImageColor3) then return true end
    end
    if cachedName:IsA("TextLabel") and isYellowColor(cachedName.TextColor3) then
      return true
    end
    local sName = cachedName:FindFirstChildOfClass("UIStroke")
    if sName and sName.Enabled and sName.Transparency < 0.9 then
      if isYellowColor(sName.Color) or (sName.Color.R + sName.Color.G > 1.2 and sName.Color.B < 0.5) then
        return true
      end
    end
    local sBtn = cachedBtn:FindFirstChildOfClass("UIStroke")
    if sBtn and sBtn.Enabled and sBtn.Transparency < 0.9 and isYellowColor(sBtn.Color) then
      return true
    end
    return false
  end

  local function tryFireParryPunch(srcTag)
    if not __PLUS_GEN_ALIVE or not autoPunch then return end
    local nowT = os.clock()
    if nowT - lastPunchAt < 0.65 then return end
    local c = localPlayer.Character
    if not (c and c.Parent) then return end
    if not isParryState() then return end
    local myRoot = c:FindFirstChild("HumanoidRootPart")
    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    local ckRoot, bd = nil, 15.5
    if kf and myRoot then
      for _, k in ipairs(kf:GetChildren()) do
        local r = k:FindFirstChild("HumanoidRootPart")
        if r and players:GetPlayerFromCharacter(k) then
          local d = (r.Position - myRoot.Position).Magnitude
          if d < bd then bd, ckRoot = d, r end
        end
      end
    end
    if ckRoot and myRoot then
      lastPunchAt = nowT
      stopTransientWatcher()
      local pDelay = tonumber(v12) or 0
      if pDelay <= 0 then
        if v2.get("a720Telemetry", false) then
          Host.mute("[CS] * punch fired (" .. tostring(srcTag or "parry") .. " + range)")
        end
        makeSound()
      else
        task.delay(pDelay, function()
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoPunch then return end
          local c2 = localPlayer.Character
          local r2 = c2 and c2:FindFirstChild("HumanoidRootPart")
          local h2 = c2 and c2:FindFirstChildOfClass("Humanoid")
          if not (r2 and h2 and h2.Health > 0) then return end
          if v2.get("a720Telemetry", false) then
            Host.mute("[CS] * punch fired (" .. tostring(srcTag or "parry") .. " + delay=" .. tostring(pDelay) .. ")")
          end
          makeSound()
        end)
      end
    end
  end

  local watcherStartT = 0
  local function onParrySignal(srcTag)
    if not __PLUS_GEN_ALIVE or not autoPunch then return end
    if isParryState() then
      tryFireParryPunch(srcTag)
      if os.clock() - lastPunchAt < 0.1 then return end
    end
    watcherStartT = os.clock()
    if not transientWatcher then
      transientWatcher = runService.Heartbeat:Connect(function()
        if not __PLUS_GEN_ALIVE or not autoPunch or os.clock() - watcherStartT > 1.35 then
          stopTransientWatcher()
          return
        end
        if isParryState() then
          tryFireParryPunch("transient")
        end
      end)
    end
  end
  rawset(_G, "__CS_PARRY_POKE", onParrySignal)

  local function hookStroke(st)
    if not (st and st:IsA("UIStroke")) then return end
    parryConns[#parryConns + 1] = st:GetPropertyChangedSignal("Color"):Connect(function()
      onParrySignal("stroke-color")
    end)
    parryConns[#parryConns + 1] = st:GetPropertyChangedSignal("Enabled"):Connect(function()
      onParrySignal("stroke-enabled")
    end)
    parryConns[#parryConns + 1] = st:GetPropertyChangedSignal("Transparency"):Connect(function()
      onParrySignal("stroke-trans")
    end)
  end

  local function bindPunchButton(btn, nameLbl, cdLbl)
    clearParryConns()
    cachedBtn, cachedName, cachedCd = btn, nameLbl, cdLbl
    cachedIcon = btn:FindFirstChild("Icon") or btn:FindFirstChildWhichIsA("ImageLabel")
    pcall(function()
      parryConns[#parryConns + 1] = btn:GetPropertyChangedSignal("BackgroundColor3"):Connect(function()
        onParrySignal("btn-bg")
      end)
      parryConns[#parryConns + 1] = btn.AttributeChanged:Connect(function()
        onParrySignal("btn-attr")
      end)
      if btn:IsA("ImageButton") then
        parryConns[#parryConns + 1] = btn:GetPropertyChangedSignal("ImageColor3"):Connect(function()
          onParrySignal("btn-img")
        end)
      end
      if cachedIcon and cachedIcon:IsA("ImageLabel") then
        parryConns[#parryConns + 1] = cachedIcon:GetPropertyChangedSignal("ImageColor3"):Connect(function()
          onParrySignal("icon-img")
        end)
      end
      if nameLbl and nameLbl:IsA("TextLabel") then
        parryConns[#parryConns + 1] = nameLbl:GetPropertyChangedSignal("TextColor3"):Connect(function()
          onParrySignal("name-col")
        end)
        parryConns[#parryConns + 1] = nameLbl.AttributeChanged:Connect(function()
          onParrySignal("name-attr")
        end)
      end
      if cdLbl and cdLbl:IsA("TextLabel") then
        parryConns[#parryConns + 1] = cdLbl:GetPropertyChangedSignal("Text"):Connect(function()
          if cdLbl.Text == "" or cdLbl.Text == "0" then
            onParrySignal("cd-ready")
          end
        end)
      end
      for _, ch in ipairs(btn:GetDescendants()) do
        if ch:IsA("UIStroke") then hookStroke(ch) end
      end
      parryConns[#parryConns + 1] = btn.DescendantAdded:Connect(function(desc)
        if desc:IsA("UIStroke") then
          hookStroke(desc)
          onParrySignal("stroke-added")
        end
      end)
    end)
  end

  local apPgConn, apCharConn

  local function stopAutoPunchConns()
    stopTransientWatcher()
    clearParryConns()
    if apPgConn then pcall(function() apPgConn:Disconnect() end) apPgConn = nil end
    if apCharConn then pcall(function() apCharConn:Disconnect() end) apCharConn = nil end
    cachedBtn, cachedName, cachedCd, cachedIcon = nil, nil, nil, nil
  end

  local function resolveAndBindPunch()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoPunch then return end
    local pg = localPlayer:FindFirstChild("PlayerGui")
    local mu = pg and pg:FindFirstChild("MainUI")
    local ac = mu and mu:FindFirstChild("AbilityContainer")
    local b = ac and ac:FindFirstChild("Punch")
    if cachedBtn and cachedBtn == b and cachedBtn.Parent then return end
    local n = b and b:FindFirstChild("AbilityName")
    local cd = b and b:FindFirstChild("CooldownTime")
    if b and n and cd then
      bindPunchButton(b, n, cd)
    end
  end

  local function syncAutoPunchState()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoPunch then
      stopAutoPunchConns()
      return
    end
    resolveAndBindPunch()
    if not apPgConn then
      local pg = localPlayer:FindFirstChild("PlayerGui") or waitForChild
      if pg then
        apPgConn = pg.DescendantAdded:Connect(function(desc)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoPunch then return end
          if desc.Name == "Punch" and desc.Parent and desc.Parent.Name == "AbilityContainer" then
            task.defer(resolveAndBindPunch)
          end
        end)
      end
    end
    if not apCharConn then
      apCharConn = localPlayer.CharacterAdded:Connect(function()
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoPunch then return end
        task.delay(0.5, function()
          if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and autoPunch then resolveAndBindPunch() end
        end)
        task.delay(1.5, function()
          if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and autoPunch then resolveAndBindPunch() end
        end)
      end)
    end
  end

  rawset(_G, "__CS_AUTOPUNCH_STOP", stopAutoPunchConns)
  rawset(_G, "__CS_AUTOPUNCH_SYNC", syncAutoPunchState)
  syncAutoPunchState()
  if autoPunch then
    task.delay(1, function()
      if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and autoPunch then
        resolveAndBindPunch()
      end
    end)
  end

  rawset(_G, "__CS_AUTOPUNCH_DIAG", function()
    return {
      alive = __PLUS_GEN_ALIVE,
      autoPunch = autoPunch,
      bound = (cachedBtn ~= nil and cachedBtn.Parent ~= nil),
      conns = #parryConns,
      parryReady = isParryState(),
      transient = (transientWatcher ~= nil),
    }
  end)

  rawset(_G, "__CS_HDT_DIAG", function()
    local lc = 0
    if HDT_BLOCK_LOOKUP then for _ in pairs(HDT_BLOCK_LOOKUP) do lc += 1 end end
    return {
      alive = __PLUS_GEN_ALIVE,
      hdtKeo = hdtKeo,
      hdtSpeed = hdtSpeed,
      inProgress = HDT_InProgress,
      has_startHDT = (type(startHDT) == "function"),
      lookupCount = lc,
    }
  end)
end)

local visFolder = Instance.new("Folder")
visFolder.Name = "PlusVis_DLCHUB"
visFolder.Parent = workspaceService
local visPool, visUsed = {}, 0
local function getVisPart(n)
  local p = visPool[n]
  if not p then
    p = Instance.new("Part")
    p.Anchored, p.CanCollide, p.CanQuery, p.CanTouch, p.CastShadow = true, false, false, false, false
    p.Material = Enum.Material.Neon
    p.Parent = visFolder
    visPool[n] = p
  end
  return p
end
local function visHideAll()
  for n = 1, visUsed do
    visPool[n].Transparency = 1
  end
  visUsed = 0
end
local function f18() visHideAll() end
local function placeLine(a, b, color, trans, thick)
  local mag = (b - a).Magnitude
  local p = getVisPart(visUsed + 1)
  visUsed += 1
  if mag < 0.05 then
    p.Transparency = 1
    return
  end
  p.Size = Vector3.new(thick, thick, mag)
  p.CFrame = CFrame.lookAt((a + b) / 2, b)
  p.Color = color
  p.Transparency = trans
end
local function placeDot(pos, color, trans, size)
  local p = getVisPart(visUsed + 1)
  visUsed += 1
  p.Size = Vector3.new(size, size, size)
  p.CFrame = CFrame.new(pos)
  p.Color = color
  p.Transparency = trans
end
RAD_SEGMENTS = 24
radCircleLUT = {}
for m = 0, RAD_SEGMENTS do
  radCircleLUT[m] = Vector2.new(math.cos(m / RAD_SEGMENTS * 2 * math.pi), math.sin(m / RAD_SEGMENTS * 2 * math.pi))
end
visRayParams = RaycastParams.new()
visRayParams.FilterType = Enum.RaycastFilterType.Exclude
visRayParams.FilterDescendantsInstances = { visFolder }
local function getFloorY(pos)
  local hit = workspaceService:Raycast(pos, Vector3.new(0, -50, 0), visRayParams)
  if hit then
    return hit.Position.Y + 0.05
  end
  return pos.Y - 3
end
VIS_PURPLE = Color3.fromRGB(160, 80, 255)
VIS_RED = Color3.fromRGB(255, 80, 80)
VIS_GREEN = Color3.fromRGB(50, 255, 100)
VIS_GRAY = Color3.fromRGB(150, 150, 150)
local function visRotY(v, ang)
  local c, s = math.cos(ang), math.sin(ang)
  return Vector3.new(v.X * c + v.Z * s, 0, -v.X * s + v.Z * c)
end
local setVisLoop
local function visWanted()
  if not (default and autoBlock) or a742pHitboxMode then return false end
  local myChar = localPlayer.Character
  local holder = myChar and myChar.Parent
  return not (holder and holder.Name == "Killers")
end
local f19
do
  local a742uVisAcc = 0
  local coneWatchers = {}
  local coneWatcherConn = nil

  local function clearConeWatchers()
    if coneWatcherConn then
      pcall(function() coneWatcherConn:Disconnect() end)
      coneWatcherConn = nil
    end
    table.clear(coneWatchers)
  end

  local function evalConeState(kModel, kHrp, myChar, myHrp)
    if not (kHrp and myHrp) then
      return false, false, false, math.huge, -1, 0, 0, Vector3.new(0, 0, -1)
    end
    local kpos = kHrp.Position
    local myPos = myHrp.Position
    local dx = myPos.X - kpos.X
    local dz = myPos.Z - kpos.Z
    local flatDist = math.sqrt(dx * dx + dz * dz)
    local dy = math.abs(myPos.Y - kpos.Y)

    local pingBonus = abPing.reachBonus(kHrp)
    local coneRadius = math.clamp(tonumber(visionRange) or 13.5, 2.0, 25.0) + pingBonus
    local circleRadius = math.max(tonumber(circleRange) or 18.0, coneRadius + 1.0) + pingBonus
    local inCircle = (flatDist <= circleRadius) and (dy <= 15.0)

    local rawLook = kHrp.CFrame.LookVector
    local lookFlat = Vector3.new(rawLook.X, 0, rawLook.Z)
    lookFlat = (lookFlat.Magnitude > 0.01 and lookFlat.Unit) or Vector3.new(0, 0, -1)

    local toSurvFlat = (flatDist > 0.001) and Vector3.new(dx / flatDist, 0, dz / flatDist) or lookFlat
    local frontDot = lookFlat:Dot(toSurvFlat)

    local retreating = false
    if flatDist > math.max(10.5, coneRadius * 0.72) then
      local kVel = kHrp.AssemblyLinearVelocity
      local myVel = myHrp.AssemblyLinearVelocity
      local relVx = kVel.X - myVel.X
      local relVz = kVel.Z - myVel.Z
      local closingSpd = relVx * toSurvFlat.X + relVz * toSurvFlat.Z
      if closingSpd < -4.5 then
        retreating = true
      end
    end

    local halfAngle = math.rad(math.clamp((visionAngle or 85) + abPing.angleBonus() * 2, 15, 220) * 0.5)
    local cosHalf = math.cos(halfAngle)

    -- Green when any part of the character (center or box corners) is inside the wedge.
    local inCone = false
    if dy <= 15.0 then
      if flatDist <= coneRadius and frontDot >= cosHalf then
        inCone = true
      elseif myChar and flatDist <= (coneRadius + 9.0) then
        local lx, lz = lookFlat.X, lookFlat.Z
        local function pointInside(px, pz)
          local pdx = px - kpos.X
          local pdz = pz - kpos.Z
          local pdm = math.sqrt(pdx * pdx + pdz * pdz)
          if pdm <= 0.01 then return true end
          if pdm > coneRadius then return false end
          return (lx * pdx + lz * pdz) / pdm >= cosHalf
        end
        for _, pp in ipairs(myChar:GetChildren()) do
          local ppName = pp.Name
          local isArm = ppName:find("Arm", 1, true) or ppName:find("Hand", 1, true)
          if pp:IsA("BasePart") and not isArm and (pp.Transparency < 1 or ppName == "HumanoidRootPart") then
            local cf, sz = pp.CFrame, pp.Size * 0.5
            local pos = cf.Position
            if pointInside(pos.X, pos.Z) then
              inCone = true
              break
            end
            for sx = -1, 1, 2 do
              for sy = -1, 1, 2 do
                for sz2 = -1, 1, 2 do
                  local c = cf:PointToWorldSpace(Vector3.new(sx * sz.X, sy * sz.Y, sz2 * sz.Z))
                  if pointInside(c.X, c.Z) then
                    inCone = true
                    break
                  end
                end
                if inCone then break end
              end
              if inCone then break end
            end
            if inCone then break end
          end
        end
      end
    end

    local closeCore = false
    if not retreating and dy <= 12.0 and flatDist < 5.0 and frontDot >= -0.15 then
      closeCore = true
    end

    return inCircle, inCone, closeCore, flatDist, frontDot, coneRadius, circleRadius, lookFlat
  end

  local function stepConeWatchers()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock or a742pHitboxMode then
      clearConeWatchers()
      return
    end
    local myChar = localPlayer.Character
    local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local myHum = myChar and myChar:FindFirstChildOfClass("Humanoid")
    if not (myHrp and myHum and myHum.Health > 0) then
      clearConeWatchers()
      return
    end
    local canAct = f12()
    local nowClock = os.clock()
    local nowTick = tick()
    for km, st in pairs(coneWatchers) do
      local kHrp = (km and km.Parent) and km:FindFirstChild("HumanoidRootPart") or nil
      if not kHrp or not canAct or (v36[km] and nowTick < v36[km]) then
        coneWatchers[km] = nil
      else
        local inCir, inCn, closeCr, fDist, fDot = evalConeState(km, kHrp, myChar, myHrp)
        st.lastDist, st.lastDot = fDist, fDot
        if inCir and (inCn or closeCr) then
          coneWatchers[km] = nil
          v36[km] = nowTick + 0.5
          f17(km)
        elseif nowClock > st.deadline then
          coneWatchers[km] = nil
          if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
            pcall(_G.__CS_BLK_LOG.rec, km, "REJECT:facing", fDist, fDot)
          end
        end
      end
    end
    if next(coneWatchers) == nil and coneWatcherConn then
      pcall(function() coneWatcherConn:Disconnect() end)
      coneWatcherConn = nil
    end
  end

  local function armConeWatcher(km, initDist, initDot)
    coneWatchers[km] = {
      deadline = os.clock() + 0.30,
      lastDist = initDist,
      lastDot = initDot,
    }
    if not coneWatcherConn then
      coneWatcherConn = runService.RenderStepped:Connect(stepConeWatchers)
    end
  end

  local CONE_ARC_SEGS = 8
  local a742uVisStep = function(delta930)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then
      if a742uVisConn then a742uVisConn:Disconnect() a742uVisConn = nil end
      return
    end
    if not visWanted() then
      if visUsed > 0 then visHideAll() end
      if setVisLoop then setVisLoop(false) end
      return
    end
    local myChar = localPlayer.Character
    if not myChar then
      if visUsed > 0 then visHideAll() end
      return
    end
    a742uVisAcc += (delta930 or 0.016)
    if a742uVisAcc < 0.05 then return end
    a742uVisAcc = 0
    local myHRP = myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then
      if visUsed > 0 then visHideAll() end
      return
    end
    local pf4 = workspaceService:FindFirstChild("Players")
    local killers4 = pf4 and pf4:FindFirstChild("Killers")
    if not killers4 then
      if visUsed > 0 then visHideAll() end
      return
    end
    visHideAll()
    for _, k in ipairs(killers4:GetChildren()) do
      local hrp9 = k:FindFirstChild("HumanoidRootPart")
      if hrp9 then
        local kpos = hrp9.Position
        local inCircle, inCone, _, _, _, coneRadius, circleRadius, lookFlat = evalConeState(k, hrp9, myChar, myHRP)
        local floorY = getFloorY(kpos)
        local cy = Vector3.new(kpos.X, floorY + 0.1, kpos.Z)
        if v8 then
          local rColor = inCircle and VIS_RED or VIS_PURPLE
          local rTrans = inCircle and 0.08 or 0.2
          for m = 0, RAD_SEGMENTS - 1 do
            local a = radCircleLUT[m]
            local b = radCircleLUT[m + 1]
            placeLine(cy + Vector3.new(a.X, 0, a.Y) * circleRadius, cy + Vector3.new(b.X, 0, b.Y) * circleRadius, rColor, rTrans, 0.12)
          end
        end
        if default then
          local cColor = inCone and VIS_GREEN or VIS_PURPLE
          local cTrans = inCone and 0.05 or 0.2
          local dotTrans = inCone and 0 or 0.1
          local dotSize = inCone and 0.55 or 0.35
          local half = math.rad(math.clamp(visionAngle or 85, 15, 200) * 0.5)
          local wingL = visRotY(lookFlat, half) * coneRadius
          local wingR = visRotY(lookFlat, -half) * coneRadius
          placeLine(cy, cy + wingL, cColor, cTrans, 0.12)
          placeLine(cy, cy + wingR, cColor, cTrans, 0.12)
          for s = 1, CONE_ARC_SEGS do
            local a0 = -half + (2 * half) * ((s - 1) / CONE_ARC_SEGS)
            local a1 = -half + (2 * half) * (s / CONE_ARC_SEGS)
            local p0 = cy + visRotY(lookFlat, a0) * coneRadius
            local p1 = cy + visRotY(lookFlat, a1) * coneRadius
            placeLine(p0, p1, cColor, cTrans, 0.12)
          end
          placeDot(cy, cColor, dotTrans, dotSize)
          placeDot(cy + wingL, cColor, dotTrans, dotSize)
          placeDot(cy + wingR, cColor, dotTrans, dotSize)
          placeDot(cy + lookFlat * coneRadius, cColor, dotTrans, dotSize)
        end
      end
    end
  end

  setVisLoop = function(on)
    if on and not a742uVisConn then
      a742uVisAcc = 0
      a742uVisConn = runService.RenderStepped:Connect(a742uVisStep)
    elseif not on and a742uVisConn then
      a742uVisConn:Disconnect()
      a742uVisConn = nil
      if visUsed > 0 then visHideAll() end
    end
  end
  if visWanted() then setVisLoop(true) end

  local function syncVisConeLoop()
    if setVisLoop then
      setVisLoop(visWanted())
    elseif not visWanted() and f18 then
      pcall(f18)
    end
  end
  local function applyAutoBlockToggle(newVal, syncUiToggle)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    autoBlock = newVal and true or false
    if not autoBlock then
      clearConeWatchers()
      if a742pClearBoxes then pcall(a742pClearBoxes) end
    elseif a742pSyncLoop then
      pcall(a742pSyncLoop)
    end
    if a742jPaint then pcall(a742jPaint) end
    v2.set("guestAutoBlockAudioOn", autoBlock)
    if _G.__CS_SYNC_AB_EARS then pcall(_G.__CS_SYNC_AB_EARS, autoBlock) end
    syncVisConeLoop()
    if syncUiToggle then
      pcall(function()
        local prevBoot = uiBoot
        uiBoot = true
        local tg = CFG_UI["AutoBlock"]
        if tg and tg.SetValue then tg:SetValue(autoBlock) elseif tg and tg.Set then tg:Set(autoBlock) end
        uiBoot = prevBoot
      end)
    end
  end
  local lg = _G.__CS_BLK_LOG
  if type(lg) == "table" then
    lg.syncVis = syncVisConeLoop
    lg.toggleAB = applyAutoBlockToggle
    lg.clearConeWatchers = clearConeWatchers
    lg.evalCone = evalConeState
  end

  BLOCKABLE_ATTACKS = { "slash", "enragedslash", "stab", "attack", "punch", "swing", "golemslash" }
  f19 = function(animType3, p11)
    if not autoBlock then
      return
    end

    if not animType3 or not table.find(BLOCKABLE_ATTACKS, tostring(animType3):lower()) then
      return
    end

    if not p11 or not p11.Parent then
      return
    end

    local blockReadyNow = f12()
    if not blockReadyNow and not (autoCharge and chargeReady()) then
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:cooldown")
      end
      return
    end

    if v36[p11] and tick() < v36[p11] then
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:debounce")
      end
      return
    end

    local character6 = localPlayer.Character
    local humanoidRootPart7 = character6 and character6:FindFirstChild("HumanoidRootPart")

    if not humanoidRootPart7 then
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:no-hrp")
      end
      return
    end

    local v97 = p11
    local humanoidRootPart8 = v97:FindFirstChild("HumanoidRootPart")

    if not humanoidRootPart8 then
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:no-killer-hrp")
      end
      return
    end

    if not blockReadyNow then
      local v98 = ((f14(v97) or humanoidRootPart8.Position) - humanoidRootPart7.Position).Magnitude ^ 2
      local v102 = chargeMaxRange or 20
      if v98 > v102 * v102 then
        if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:range", math.sqrt(v98))
        end
        return
      else
        local _, _, closeCore, _, frontDot = evalConeState(v97, humanoidRootPart8, character6, humanoidRootPart7)
        local v105 = math.cos(math.rad(math.clamp(visionAngle or 85, 15, 200) * 0.5))
        if not (closeCore or frontDot >= v105) then
          if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
            pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:facing", math.sqrt(v98), frontDot)
          end
          return
        end
      end
      f17(v97)
      v36[p11] = tick() + 0.5
      return
    end

    if not a742pHitboxMode then
      local inCircle, inCone, closeCore, flatDist, frontDot = evalConeState(v97, humanoidRootPart8, character6, humanoidRootPart7)
      if not inCircle then
        if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.rec, p11, "REJECT:range", flatDist)
        end
        return
      end
      if inCone or closeCore then
        coneWatchers[p11] = nil
        f17(v97)
        v36[p11] = tick() + 0.5
        return
      end
      armConeWatcher(p11, flatDist, frontDot)
      return
    end

    f17(v97)
    v36[p11] = tick() + 0.5
  end
end

A655_SWING = {}

local M1_ROLES_BY_KILLER = {
  Azure = { "SlashWindup", "SmashWindup", "Slash", "Smash" },
  Nosferatu = { "SlashGround", "Swing", "Bite", "Slash" },
  ["#Nosferatwo"] = { "SlashGround", "Swing", "Bite", "Slash" },
  Sixer = { "Swing", "Chomp", "Bite", "Slash" },
}

local function a655ExtractIds(val, roleName, out, depth)
  if (depth or 0) > 3 or val == nil then return end
  if type(val) == "string" or type(val) == "number" then
    local id = tostring(val):match("%d+")
    if id and not out[id] then out[id] = roleName end
  elseif typeof(val) == "Instance" and val:IsA("Sound") then
    local id = tostring(val.SoundId):match("%d+")
    if id and not out[id] then out[id] = roleName end
  elseif type(val) == "table" then
    for _, subv in pairs(val) do
      a655ExtractIds(subv, roleName, out, (depth or 0) + 1)
    end
  end
end

local function extractSoundRoleMap(soundTbl, order)
  local out = {}
  for _, role in ipairs(order) do
    a655ExtractIds(soundTbl[role], role, out, 0)
  end
  if next(out) then return out end
  return nil
end

local cacheBaseM1 = {}
local cacheSkinM1 = {}
local cacheAnimM1 = {}

local function a655ScanM1(kname)
  local key = tostring(kname or "")
  if cacheBaseM1[key] ~= nil then
    return cacheBaseM1[key] ~= false and cacheBaseM1[key] or nil
  end
  local as = replicatedStorage:FindFirstChild("Assets")
  local ks = as and as:FindFirstChild("Killers")
  local base = (kname or ""):gsub("^[!#]", "")
  local dir = ks and (ks:FindFirstChild(kname or "") or ks:FindFirstChild(base))
  local cfg = dir and dir:FindFirstChild("Config")
  if not cfg then return nil end
  local ok, tab = pcall(function() return require(cfg) end)
  if not ok or type(tab) ~= "table" then return nil end
  local so = (type(tab.Sounds) == "table" and tab.Sounds) or tab
  local order = M1_ROLES_BY_KILLER[kname] or M1_ROLES_BY_KILLER[base] or { "Swing", "Bite", "Slash", "SlashGround" }
  local res = extractSoundRoleMap(so, order)
  cacheBaseM1[key] = res or false
  return res
end

local function a655SkinM1(basename, skin)
  local key = tostring(basename or "") .. ":" .. tostring(skin or "")
  if cacheSkinM1[key] ~= nil then
    return cacheSkinM1[key] ~= false and cacheSkinM1[key] or nil
  end
  local sd = replicatedStorage:FindFirstChild("Assets") and replicatedStorage.Assets:FindFirstChild("Skins")
  local kk2 = sd and sd:FindFirstChild("Killers")
  local kd = kk2 and kk2:FindFirstChild(basename)
  local sdir = kd and kd:FindFirstChild(skin)
  local scfg = sdir and sdir:FindFirstChild("Config")
  if not scfg then return nil end
  local ok2, stab = pcall(function() return require(scfg) end)
  local sso = (ok2 and type(stab) == "table" and type(stab.Sounds) == "table") and stab.Sounds or nil
  if not sso then
    cacheSkinM1[key] = false
    return nil
  end
  local order = M1_ROLES_BY_KILLER[basename] or { "Swing", "Bite", "Slash", "SlashGround" }
  local res = extractSoundRoleMap(sso, order)
  cacheSkinM1[key] = res or false
  return res
end

local function a742oCollectAnimIds(kname, skin)
	local cacheKey = tostring(kname or "") .. ":" .. tostring(skin or "")
	if cacheAnimM1[cacheKey] then
		return cacheAnimM1[cacheKey]
	end
	local function a742oAnimIdsFromConfig(cfgInst, order)
		local out = {}
		if not cfgInst then return out end
		local ok, tab = pcall(require, cfgInst)
		if not ok or type(tab) ~= "table" or type(tab.Animations) ~= "table" then return out end
		for _, role in ipairs(order) do
			local v = tab.Animations[role]
			local function push(x, depth)
				if type(x) == "string" then
					local id = x:match("%d+")
					if id then out[#out + 1] = id end
				elseif type(x) == "table" and (depth or 0) < 3 then
					for _, vv in pairs(x) do push(vv, (depth or 0) + 1) end
				end
			end
			push(v, 0)
		end
		return out
	end
	local order = { "Attack", "Slash", "SlashAir", "EnragedSlash", "Bite", "Stab", "SlashGround", "GolemSlash" }
	local as = replicatedStorage:FindFirstChild("Assets")
	local ks = as and as:FindFirstChild("Killers")
	local base = (kname or ""):gsub("^[!#]", "")
	local dir = ks and (ks:FindFirstChild(kname or "") or ks:FindFirstChild(base))
	local out = a742oAnimIdsFromConfig(dir and dir:FindFirstChild("Config"), order)
	if skin and skin ~= "" then
		local sd = as and as:FindFirstChild("Skins")
		local kd = sd and sd:FindFirstChild("Killers")
		local sdir = kd and kd:FindFirstChild(base)
		local skinDir = sdir and sdir:FindFirstChild(skin)
		local so = a742oAnimIdsFromConfig(skinDir and skinDir:FindFirstChild("Config"), order)
		if #so > 0 then
			for _, sid in ipairs(so) do out[#out + 1] = sid end
		end
	end
	if #out > 0 then
		cacheAnimM1[cacheKey] = out
	end
	return out
end
local function a655ScanRound()
  local newMap = {}
  A655_SKINS = {}
  local pf = workspaceService:FindFirstChild("Players")
  local kf = pf and pf:FindFirstChild("Killers")
  if not kf then return end
  for _, m in ipairs(kf:GetChildren()) do
    local baseIds = a655ScanM1(m.Name)
    local skin = m:GetAttribute("SkinName")
    local hasAny = false
    if baseIds then
      for id, role in pairs(baseIds) do
        newMap[id] = m.Name
        if skin and skin ~= "" then A655_SKINS[id] = skin end
        A663_LOG("SCAN", id, m.Name, role)
        hasAny = true
      end
    end
    if skin and skin ~= "" then
      local basename = m.Name:gsub("^[!#]", "")
      local skinIds = a655SkinM1(basename, skin)
      if skinIds then
        for sid, srole in pairs(skinIds) do
          newMap[sid] = m.Name
          A655_SKINS[sid] = skin
          hasAny = true
          if v2.get("a720Telemetry", false) then Host.mute("[CS] scan-skin: killer=" .. m.Name .. " skin=" .. skin .. " role=" .. tostring(srole) .. " m1-id=" .. sid) end
        end
      end
    end
    if not hasAny then
      if v2.get("a720Telemetry", false) then Host.mute("[CS] scan-miss: " .. m.Name .. " - no M1 voice, no block (skill-friendly)") end
    end
  end
  A655_SWING = newMap
  local animMap = {}
  for _, m in ipairs(kf:GetChildren()) do
    local okA, idsA = pcall(a742oCollectAnimIds, m.Name, m:GetAttribute("SkinName"))
    if okA and type(idsA) == "table" then
      for _, aid in ipairs(idsA) do animMap[tostring(aid)] = m.Name end
      if v2.get("a720Telemetry", false) and #idsA > 0 then Host.mute("[CS] anim-scan: " .. m.Name .. " m1-anims=" .. #idsA) end
    end
  end
  A742o_ANIM = animMap
end
local function a655ResolveKiller(inst)
  local pf = workspaceService:FindFirstChild("Players")
  local ks = pf and pf:FindFirstChild("Killers")
  if not ks then return nil end
  local cur = inst
  while cur and cur ~= workspaceService do
    if cur.Parent == ks then return cur end
    cur = cur.Parent
  end
  return nil
end

A663_LOG = function(kind, sId, killerName, roleName)
  if not v2.get("a720Telemetry", false) then return end
  local skin = (A655_SKINS and sId and A655_SKINS[tostring(sId)]) or "none"
  local base = "?"
  if killerName then
    base = tostring(killerName)
  end
  Host.mute("[CS] " .. tostring(kind) .. " | id=" .. tostring(sId) .. " | role=" .. tostring(roleName) .. " | killer=" .. base .. " | skin=" .. skin)
end
a663Seen = {}
a655EarConn = nil
A655_SKINS = nil
a665UiKey = nil
a742oAnimM1 = v2.get("a742oAnimM1", false)
A742o_ANIM = nil
a742jConn = nil
a742jBeganConn = nil
a742jGui = nil
a742jPaint = nil
killerSoundConns = {}

a655FolderConns = {}

clearKillerSoundConns = function()
  for k, v in pairs(killerSoundConns) do
    killerSoundConns[k] = nil
    if type(v) == "function" then
      pcall(v)
    else
      pcall(function() v:Disconnect() end)
    end
  end
  pcall(function()
    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if kf then
      for _, d in ipairs(kf:GetDescendants()) do
        if d:IsA("Sound") then
          d:SetAttribute("__A655_ARMED", nil)
          d:SetAttribute("__A655_WAIT_ID", nil)
        end
      end
    end
  end)
end

do
  local function dispatchKillerM1(km)
    if a742pHitboxMode and (f12() or (autoCharge and chargeReady())) then
      a742pSpawnBox(km)
    else
      task.spawn(f19, "swing", km)
    end
  end

  local function disconnectConnArray(list)
    for i = #list, 1, -1 do
      local c = list[i]
      list[i] = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local function pruneOrphanKillerConns(connMap, kf, mountingMap)
    for k0, c0 in pairs(connMap) do
      if not (k0 and k0.Parent and kf and k0:IsDescendantOf(kf)) then
        mountingMap[k0] = nil
        pcall(function() k0:SetAttribute("__A641_ANIM_EAR", nil) end)
        pcall(function() c0:Disconnect() end)
        connMap[k0] = nil
      end
    end
  end

  a655ArmSound = function(d)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock then return end
    if not (d and d:IsA("Sound") and d.Parent) then return end
    local id = tostring(d.SoundId):match("%d+")
    if not id then
      if not d:GetAttribute("__A655_WAIT_ID") then
        d:SetAttribute("__A655_WAIT_ID", true)
        local waitConn, waitAnc
        local function dropWait()
          killerSoundConns[d] = nil
          if waitConn then pcall(function() waitConn:Disconnect() end) waitConn = nil end
          if waitAnc then pcall(function() waitAnc:Disconnect() end) waitAnc = nil end
          if d and d.Parent then pcall(function() d:SetAttribute("__A655_WAIT_ID", nil) end) end
        end
        killerSoundConns[d] = dropWait
        waitConn = d:GetPropertyChangedSignal("SoundId"):Connect(function()
          local nextId = tostring(d.SoundId):match("%d+")
          if nextId then
            dropWait()
            a655ArmSound(d)
          end
        end)
        waitAnc = d.AncestryChanged:Connect(function(_, parent)
          if not parent then dropWait() end
        end)
      end
      return
    end
    if not A655_SWING[id] then return end
    if not a663Seen[id] then a663Seen[id] = true A663_LOG("FIRST", id, A655_SWING[id], "swing") end
    if d:GetAttribute("__A655_ARMED") then return end
    A663_LOG("ARM", id, A655_SWING[id], "swing")
    d:SetAttribute("__A655_ARMED", true)
    local lastStrikeAt = 0
    local function strike663(nhan)
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or a742oAnimM1 then return end
      local curId = tostring(d.SoundId):match("%d+") or id
      if not (curId and A655_SWING[curId]) then return end
      local nowS = os.clock()
      if nowS - lastStrikeAt < 0.08 then return end
      lastStrikeAt = nowS
      local km663 = a655ResolveKiller(d)
      A663_LOG(nhan or (autoBlock and "FIRE" or "NGAT(AB-off)"), curId, km663 and km663.Name or A655_SWING[curId], "swing")
      if not autoBlock then return end

      if km663 then
        dispatchKillerM1(km663)
      end
    end
    local sig, sigPlayed, sigAnc
    local function dropArmed()
      killerSoundConns[d] = nil
      if sig then pcall(function() sig:Disconnect() end) sig = nil end
      if sigPlayed then pcall(function() sigPlayed:Disconnect() end) sigPlayed = nil end
      if sigAnc then pcall(function() sigAnc:Disconnect() end) sigAnc = nil end
      if d and d.Parent then
        pcall(function()
          d:SetAttribute("__A655_ARMED", nil)
          d:SetAttribute("__A655_WAIT_ID", nil)
        end)
      end
    end
    killerSoundConns[d] = dropArmed
    sig = d:GetPropertyChangedSignal("IsPlaying"):Connect(function()
      if d.IsPlaying then strike663(nil) end
    end)
    sigPlayed = d.Played:Connect(function()
      strike663("PLAYED")
    end)
    sigAnc = d.AncestryChanged:Connect(function(_, parent)
      if not parent then dropArmed() end
    end)
    if d.IsPlaying then strike663(nil) end
  end

  a655MountEar = function()
    if a655EarConn then a655EarConn:Disconnect() a655EarConn = nil end
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    if not autoBlock then
      clearKillerSoundConns()
      return
    end
    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if kf then
      a655EarConn = kf.DescendantAdded:Connect(function(d)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
        if d:IsA("Sound") then task.spawn(a655ArmSound, d) end
      end)
      for _, d in ipairs(kf:GetDescendants()) do
        if d:IsA("Sound") then task.spawn(a655ArmSound, d) end
      end
    end
  end

  do
    local curKillerFolder = nil
    local b14SubConns = {}
    local function dropB14SubConns()
      disconnectConnArray(b14SubConns)
    end
    local function hookKiller(k)
      if k == curKillerFolder and k and k.Parent and k:IsDescendantOf(workspaceService) then return end
      dropB14SubConns()
      curKillerFolder = k
      clearKillerSoundConns()
      if not (k and k.Parent and k:IsDescendantOf(workspaceService)) then
        a655ScanRound()
        return
      end
      if autoBlock then
        a655ScanRound()
        a655MountEar()
      end
      b14SubConns[#b14SubConns + 1] = k.ChildAdded:Connect(function(addedChild)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock then return end
        a655ScanRound()
        task.delay(0.2, function()
          if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and autoBlock and addedChild and addedChild.Parent then
            for _, d in ipairs(addedChild:GetDescendants()) do
              if d:IsA("Sound") then task.spawn(a655ArmSound, d) end
            end
          end
        end)
        task.delay(1, function()
          if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and autoBlock then a655ScanRound() end
        end)
      end)
      b14SubConns[#b14SubConns + 1] = k.ChildRemoved:Connect(function(removedChild)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
        if #k:GetChildren() == 0 then
          clearKillerSoundConns()
        else
          for s, dropFn in pairs(killerSoundConns) do
            if not (s and s.Parent and s:IsDescendantOf(workspaceService)) or (removedChild and s:IsDescendantOf(removedChild)) then
              killerSoundConns[s] = nil
              if type(dropFn) == "function" then
                pcall(dropFn)
              else
                pcall(function() dropFn:Disconnect() end)
              end
            end
          end
        end
        if autoBlock then a655ScanRound() end
      end)
      b14SubConns[#b14SubConns + 1] = k.AncestryChanged:Connect(function(_, parent)
        if not parent or not k:IsDescendantOf(workspaceService) then
          if curKillerFolder == k then
            dropB14SubConns()
            curKillerFolder = nil
            clearKillerSoundConns()
            a655ScanRound()
          end
        end
      end)
    end
    local curPlayersFolder = nil
    local b14PfConns = {}
    local function dropB14PfConns()
      disconnectConnArray(b14PfConns)
    end
    local function bindPlayersFolder(pf)
      if pf == curPlayersFolder and pf and pf.Parent then return end
      dropB14PfConns()
      curPlayersFolder = pf
      if not (pf and pf.Parent) then return end
      local kf = pf:FindFirstChild("Killers")
      if kf then hookKiller(kf) end
      b14PfConns[#b14PfConns + 1] = pf.ChildAdded:Connect(function(c)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
        if c.Name == "Killers" then
          hookKiller(c)
          task.delay(0.5, function()
            if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock then return end
            local k2 = pf:FindFirstChild("Killers")
            if k2 then
              a655ScanRound()
              a655MountEar()
            end
          end)
        end
      end)
      b14PfConns[#b14PfConns + 1] = pf.ChildRemoved:Connect(function(c)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
        if c == curKillerFolder or c.Name == "Killers" then
          hookKiller(pf:FindFirstChild("Killers"))
        end
      end)
    end
    local pf0 = workspaceService:FindFirstChild("Players")
    if pf0 then bindPlayersFolder(pf0) end
    local wsConn = workspaceService.ChildAdded:Connect(function(c)
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
      if c.Name == "Players" then
        task.defer(bindPlayersFolder, c)
      end
    end)
    a655FolderConns[#a655FolderConns + 1] = {
      Disconnect = function()
        if wsConn then pcall(function() wsConn:Disconnect() end) wsConn = nil end
        dropB14PfConns()
        dropB14SubConns()
        curPlayersFolder = nil
        curKillerFolder = nil
      end,
    }
    local n = 0
    for _ in pairs(A655_SWING) do n += 1 end
    if v2.get("a720Telemetry", false) then Host.mute("[CS] m1-round ear: scoped to Killers (" .. n .. " M1 ids) | zero-leak | telemetry=ON") end
  end

  animEarConns = setmetatable({}, { __mode = "k" })
  a742pSndTouch = setmetatable({}, { __mode = "k" })
  a742pSndConns = setmetatable({}, { __mode = "k" })
  a742pCharConns = setmetatable({}, { __mode = "k" })
  do
    local animEarMounting = setmetatable({}, { __mode = "k" })

    local function unhookAnimSound(s)
      local c0 = a742pSndConns[s]
      if c0 then pcall(function() c0:Disconnect() end) a742pSndConns[s] = nil end
      a742pSndTouch[s] = nil
    end

    local function hookAnimSound(s)
      if s and s:IsA("Sound") and s.Parent and s:IsDescendantOf(workspaceService) and not a742pSndConns[s] then
        a742pSndTouch[s] = 0
        local cId = s:GetPropertyChangedSignal("SoundId"):Connect(function()
          a742pSndTouch[s] = os.clock()
        end)
        local cAnc
        cAnc = s.AncestryChanged:Connect(function(_, parent)
          if not parent or not s:IsDescendantOf(workspaceService) then
            unhookAnimSound(s)
          end
        end)
        a742pSndConns[s] = {
          Disconnect = function()
            if cId then pcall(function() cId:Disconnect() end) cId = nil end
            if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
          end,
        }
      end
    end

    local function unmountAnimEar(k)
      local pf = workspaceService:FindFirstChild("Players")
      local kf = pf and pf:FindFirstChild("Killers")
      if k then
        animEarMounting[k] = nil
        pcall(function() k:SetAttribute("__A641_ANIM_EAR", nil) end)
        if animEarConns[k] then pcall(function() animEarConns[k]:Disconnect() end) animEarConns[k] = nil end
        if a742pCharConns[k] then pcall(function() a742pCharConns[k]:Disconnect() end) a742pCharConns[k] = nil end
      end
      pruneOrphanKillerConns(animEarConns, kf, animEarMounting)
      pruneOrphanKillerConns(a742pCharConns, kf, animEarMounting)
      for s in pairs(a742pSndConns) do
        if not (s and s.Parent and kf and s:IsDescendantOf(kf)) or (k and s:IsDescendantOf(k)) then
          unhookAnimSound(s)
        end
      end
    end

    local function mountAnimEar(k)
      if not autoBlock or not (k and k.Parent) or k:GetAttribute("__A641_ANIM_EAR") or animEarMounting[k] then return end
      animEarMounting[k] = true
      local hum = k:FindFirstChildOfClass("Humanoid") or k:WaitForChild("Humanoid", 5)
      local an = hum and (hum:FindFirstChildOfClass("Animator") or hum:WaitForChild("Animator", 5))
      if not animEarMounting[k] then return end
      animEarMounting[k] = nil
      local pf = workspaceService:FindFirstChild("Players")
      local kf = pf and pf:FindFirstChild("Killers")
      if not (autoBlock and hum and an and k.Parent and kf and k:IsDescendantOf(kf) and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
      if k:GetAttribute("__A641_ANIM_EAR") then return end
      if animEarConns[k] then pcall(function() animEarConns[k]:Disconnect() end) animEarConns[k] = nil end
      if a742pCharConns[k] then pcall(function() a742pCharConns[k]:Disconnect() end) a742pCharConns[k] = nil end
      k:SetAttribute("__A641_ANIM_EAR", true)
      animEarConns[k] = an.AnimationPlayed:Connect(function(Track)
        if not a742oAnimM1 then return end
        local aid = Track and Track.Animation and tostring(Track.Animation.AnimationId):match("%d+")
        if aid and A742o_ANIM and A742o_ANIM[aid] and autoBlock then
          A663_LOG("ANIM-FIRE", aid, k.Name, "anim-m1")
          local nowL = os.clock()
          for s, t0 in pairs(a742pSndTouch) do
            if not s.Parent or not s:IsDescendantOf(workspaceService) then
              unhookAnimSound(s)
            elseif t0 > 0 and nowL - t0 <= 0.6 and s:IsDescendantOf(k) and s.SoundId ~= "" then
              local sidL = tostring(s.SoundId):match("%d+")
              if sidL and A655_SWING and A655_SWING[sidL] ~= k.Name then
                A655_SWING[sidL] = k.Name
                A663_LOG("SOUND-LEARN", sidL, k.Name, "anim-pair")
              end
            end
          end
          dispatchKillerM1(k)
        end
      end)
      for _, d in ipairs(k:GetDescendants()) do hookAnimSound(d) end
      local cDesc = k.DescendantAdded:Connect(function(d)
        if d:IsA("Sound") then
          task.defer(hookAnimSound, d)
        end
      end)
      local cAnc
      cAnc = k.AncestryChanged:Connect(function(_, parent)
        local pfNow = workspaceService:FindFirstChild("Players")
        local kfNow = pfNow and pfNow:FindFirstChild("Killers")
        if not parent or not (kfNow and k:IsDescendantOf(kfNow)) then
          unmountAnimEar(k)
        end
      end)
      a742pCharConns[k] = {
        Disconnect = function()
          if cDesc then pcall(function() cDesc:Disconnect() end) cDesc = nil end
          if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
        end,
      }
    end

    local function f22()
      local curAnimKf = nil
      local animKfConns = {}
      local animPfConns = {}
      local curAnimPf = nil
      local function dropAnimKfConns()
        disconnectConnArray(animKfConns)
      end
      local function dropAnimPfConns()
        disconnectConnArray(animPfConns)
      end
      local function bindAnimKillers(killers3)
        if killers3 == curAnimKf and killers3 and killers3.Parent and killers3:IsDescendantOf(workspaceService) then return end
        dropAnimKfConns()
        curAnimKf = killers3
        pcall(unmountAnimEar, nil)
        if not (killers3 and killers3.Parent and killers3:IsDescendantOf(workspaceService)) then return end
        if autoBlock then
          for _, k in ipairs(killers3:GetChildren()) do
            task.spawn(function() pcall(mountAnimEar, k) end)
          end
        end
        animKfConns[#animKfConns + 1] = killers3.ChildAdded:Connect(function(child)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock then return end
          task.wait(0.1)
          if autoBlock and child.Parent and child:IsDescendantOf(workspaceService) and __PLUS_GEN_ALIVE and not _G.__CS_KILLED then
            pcall(mountAnimEar, child)
          end
        end)
        animKfConns[#animKfConns + 1] = killers3.ChildRemoved:Connect(function(child)
          pcall(unmountAnimEar, child)
        end)
        animKfConns[#animKfConns + 1] = killers3.AncestryChanged:Connect(function(_, parent)
          if not parent or not killers3:IsDescendantOf(workspaceService) then
            if curAnimKf == killers3 then
              dropAnimKfConns()
              curAnimKf = nil
              pcall(unmountAnimEar, nil)
            end
          end
        end)
      end
      local function bindAnimPlayers(players2)
        if players2 == curAnimPf and players2 and players2.Parent then return end
        dropAnimPfConns()
        curAnimPf = players2
        if not (players2 and players2.Parent) then return end
        local k0 = players2:FindFirstChild("Killers")
        if k0 then bindAnimKillers(k0) end
        animPfConns[#animPfConns + 1] = players2.ChildAdded:Connect(function(c)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
          if c.Name == "Killers" then
            task.defer(bindAnimKillers, c)
          end
        end)
        animPfConns[#animPfConns + 1] = players2.ChildRemoved:Connect(function(c)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
          if c == curAnimKf or c.Name == "Killers" then
            bindAnimKillers(players2:FindFirstChild("Killers"))
          end
        end)
      end
      rawset(_G, "__CS_SYNC_AB_EARS", function(on)
        if not on then
          if a655EarConn then pcall(function() a655EarConn:Disconnect() end) a655EarConn = nil end
          if clearKillerSoundConns then pcall(clearKillerSoundConns) end
          pcall(unmountAnimEar, nil)
        else
          if a655ScanRound then pcall(a655ScanRound) end
          if a655MountEar then pcall(a655MountEar) end
          local pfA = workspaceService:FindFirstChild("Players")
          local kfA = pfA and pfA:FindFirstChild("Killers")
          if kfA then
            for _, k in ipairs(kfA:GetChildren()) do
              task.spawn(function() pcall(mountAnimEar, k) end)
            end
          end
        end
      end)
      local pfNow = workspaceService:FindFirstChild("Players")
      if pfNow then bindAnimPlayers(pfNow) end
      local wsAnimConn = workspaceService.ChildAdded:Connect(function(c)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
        if c.Name == "Players" then
          task.defer(bindAnimPlayers, c)
        end
      end)
      a655FolderConns[#a655FolderConns + 1] = {
        Disconnect = function()
          if wsAnimConn then pcall(function() wsAnimConn:Disconnect() end) wsAnimConn = nil end
          dropAnimPfConns()
          dropAnimKfConns()
          curAnimPf = nil
          curAnimKf = nil
        end,
      }
    end
    pcall(f22)
  end
end
-- A742p: AB detect "Hitbox OBB 0ms + Khung Vien Neon 3D" - toan hoc PointToObjectSpace + Frame-0 AntiSpin + Safe Config Reader
A742P_SIZES = { Noli = Vector3.new(5, 7, 8), Slasher = Vector3.new(5, 7, 8), c00lkidd = Vector3.new(5, 7, 7.5), ["1x1x1x1"] = Vector3.new(5, 7, 8), JohnDoe = Vector3.new(5, 7, 8), Sixer = Vector3.new(5, 7, 8), Nosferatu = Vector3.new(5, 7, 8), Azure = Vector3.new(5, 7, 8.5) }
A742P_ZOFF = { Noli = -1.7, Slasher = -2.1, c00lkidd = -1.2, ["1x1x1x1"] = -2, JohnDoe = -2.5, Sixer = 0, Nosferatu = -2, Azure = -2 }
local HB_NEON_CYAN = Color3.fromRGB(0, 210, 255)
a742pLenScale = v2.get("a742pLenScale", 1)
a742pWidScale = v2.get("a742pWidScale", 1)
a742pZExpOn = v2.get("a742pZExpOn", false)
a742pZExpSens = v2.get("a742pZExpSens", 1)
a742pAntiSpinOn = v2.get("a742pAntiSpinOn", false)
a742pAntiSpinSens = v2.get("a742pAntiSpinSens", 1)
a742pPreviewOn = v2.get("a742pPreviewOn", false)
a742pShowWire = v2.get("a742pShowWire", false)
a742pPreviewGui, a742pPreviewConn, a742pPreviewDragConn, a742pSetPreview, a742pSyncLoop = nil, nil, nil, nil, nil
a742pBoxes, a742pHeart = {}, nil
local a742pKinematics = setmetatable({}, { __mode = "k" })
local a742pFolder = Instance.new("Folder")
a742pFolder.Name = "CSABBoxes"
a742pFolder.Parent = workspaceService
do
  local killerBoxSpecCache = {}
  local M1_SIZE_KEYS = { "SlashHitboxSize", "AttackHitboxSize", "M1HitboxSize", "PunchHitboxSize", "StabHitboxSize", "HitboxSize" }
  local function isSafeM1BoxSize(v)
    return typeof(v) == "Vector3"
      and v.X >= 3.5 and v.X <= 9.0
      and v.Y >= 4.0 and v.Y <= 10.0
      and v.Z >= 5.0 and v.Z <= 11.0
  end
  local function resolveKillerBoxSpec(kModel)
    local rawName = (kModel and kModel.Name) or ""
    local base = rawName:gsub("^[!#]", "")
    local cached = killerBoxSpecCache[base]
    if cached then
      return cached.size, cached.zoff, base
    end
    local size = A742P_SIZES[base] or Vector3.new(4.5, 6, 7.5)
    local zoff = A742P_ZOFF[base] or -1.2
    pcall(function()
      local assets = replicatedStorage:FindFirstChild("Assets")
      local killers = assets and assets:FindFirstChild("Killers")
      local kDir = killers and (killers:FindFirstChild(base) or killers:FindFirstChild(rawName))
      local cfgMod = kDir and kDir:FindFirstChild("Config")
      if cfgMod and cfgMod:IsA("ModuleScript") then
        local ok, cfg = pcall(require, cfgMod)
        if ok and type(cfg) == "table" then
          for _, key in ipairs(M1_SIZE_KEYS) do
            local cand = cfg[key]
            if isSafeM1BoxSize(cand) then
              size = cand
              break
            end
          end
        end
      end
    end)
    if base ~= "" then
      killerBoxSpecCache[base] = { size = size, zoff = zoff }
    end
    return size, zoff, base
  end
  abPing.resolveBox = resolveKillerBoxSpec

  local hbWirePool, hbWireUsed = {}, 0
  local function getHbWirePart(idx)
    local p = hbWirePool[idx]
    if not (p and p.Parent == a742pFolder) then
      p = Instance.new("Part")
      p.Name = "CSHBEdge"
      p.Anchored, p.CanCollide, p.CanQuery, p.CanTouch, p.CastShadow = true, false, false, false, false
      p.Material = Enum.Material.Neon
      p.Parent = a742pFolder
      hbWirePool[idx] = p
    end
    return p
  end
  local function hideAllHbWires()
    for i = 1, hbWireUsed do
      local p = hbWirePool[i]
      if p then p.Transparency = 1 end
    end
    hbWireUsed = 0
  end
  local function placeHbWireEdge(a, b, color, trans, thick)
    local mag = (b - a).Magnitude
    hbWireUsed += 1
    local p = getHbWirePart(hbWireUsed)
    if mag < 0.02 then
      p.Transparency = 1
      return
    end
    p.Size = Vector3.new(thick, thick, mag)
    p.CFrame = CFrame.lookAt((a + b) * 0.5, b)
    p.Color = color
    p.Transparency = trans
  end
  local function drawNeonWireBox(centerCF, sizeVec, color, trans, thick)
    local hx, hy, hz = sizeVec.X * 0.5, sizeVec.Y * 0.5, sizeVec.Z * 0.5
    local th = thick or 0.11
    local c1 = centerCF * Vector3.new(-hx, -hy, -hz)
    local c2 = centerCF * Vector3.new( hx, -hy, -hz)
    local c3 = centerCF * Vector3.new( hx, -hy,  hz)
    local c4 = centerCF * Vector3.new(-hx, -hy,  hz)
    local c5 = centerCF * Vector3.new(-hx,  hy, -hz)
    local c6 = centerCF * Vector3.new( hx,  hy, -hz)
    local c7 = centerCF * Vector3.new( hx,  hy,  hz)
    local c8 = centerCF * Vector3.new(-hx,  hy,  hz)
    placeHbWireEdge(c1, c2, color, trans, th)
    placeHbWireEdge(c2, c3, color, trans, th)
    placeHbWireEdge(c3, c4, color, trans, th)
    placeHbWireEdge(c4, c1, color, trans, th)
    placeHbWireEdge(c5, c6, color, trans, th)
    placeHbWireEdge(c6, c7, color, trans, th)
    placeHbWireEdge(c7, c8, color, trans, th)
    placeHbWireEdge(c8, c5, color, trans, th)
    placeHbWireEdge(c1, c5, color, trans, th)
    placeHbWireEdge(c2, c6, color, trans, th)
    placeHbWireEdge(c3, c7, color, trans, th)
    placeHbWireEdge(c4, c8, color, trans, th)
  end

  local function evalBoxTouchOBB(boxCF, boxSize, myChar, myHrp)
    if not (myHrp and myChar) then return false end
    local halfX, halfY, halfZ = boxSize.X * 0.5, boxSize.Y * 0.5, boxSize.Z * 0.5
    local rel0 = boxCF:PointToObjectSpace(myHrp.Position)
    if math.abs(rel0.X) <= (halfX + 1.0) and math.abs(rel0.Y) <= (halfY + 1.5) and math.abs(rel0.Z) <= (halfZ + 0.65) then
      return true
    end
    for _, pp in ipairs(myChar:GetChildren()) do
      if pp:IsA("BasePart") and pp ~= myHrp then
        local rel = boxCF:PointToObjectSpace(pp.Position)
        local sz = pp.Size
        local mX = math.min(sz.X * 0.5, 0.85)
        local mY = math.min(sz.Y * 0.5, 1.25)
        local mZ = math.min(sz.Z * 0.5, 0.85)
        if math.abs(rel.X) <= (halfX + mX) and math.abs(rel.Y) <= (halfY + mY) and math.abs(rel.Z) <= (halfZ + mZ) then
          return true
        end
      end
    end
    return false
  end

  local function stepKillerBoxGeometry(kb, h9, baseX, baseY, baseZ, zoff, nowT, myHrp)
    local look = h9.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    flat = (flat.Magnitude > 0.01 and flat.Unit) or Vector3.new(0, 0, -1)
    local baseW = (baseX or 5) * (a742pWidScale or 1)
    local baseL = (baseZ or 8) * (a742pLenScale or 1) + abPing.reachBonus(h9)

    local kPos = h9.Position
    local dx, dz, dist, toSurvX, toSurvZ = 0, 0, 0, flat.X, flat.Z
    if myHrp then
      dx = myHrp.Position.X - kPos.X
      dz = myHrp.Position.Z - kPos.Z
      dist = math.sqrt(dx * dx + dz * dz)
      if dist > 0.01 then
        toSurvX = dx / dist
        toSurvZ = dz / dist
      end
    end

    local kin = a742pKinematics[kb]
    if not kin then
      kin = {
        lastPX = kPos.X,
        lastPZ = kPos.Z,
        velBX = 0,
        velBZ = 0,
        lastLookX = flat.X,
        lastLookZ = flat.Z,
        lastDot = myHrp and (flat.X * toSurvX + flat.Z * toSurvZ) or nil,
        angSpd = 0,
        extraX = 0,
        peakX = 0,
        holdUntil = 0,
        extraZ = 0,
        lastSampleT = nowT,
      }
      a742pKinematics[kb] = kin
    end

    local sampleDt = nowT - (kin.lastSampleT or nowT)
    local dtSampled = nil
    if sampleDt >= 0.015 then
      local dt = math.clamp(sampleDt, 0.015, 0.12)
      dtSampled = dt
      kin.lastSampleT = nowT

      local vx = (kPos.X - (kin.lastPX or kPos.X)) / dt
      local vz = (kPos.Z - (kin.lastPZ or kPos.Z)) / dt
      if (vx * vx + vz * vz) <= 14400 then
        kin.velBX = (kin.velBX or 0) * 0.5 + vx * 0.5
        kin.velBZ = (kin.velBZ or 0) * 0.5 + vz * 0.5
      end
      kin.lastPX, kin.lastPZ = kPos.X, kPos.Z

      local lookDot = math.clamp(flat.X * (kin.lastLookX or flat.X) + flat.Z * (kin.lastLookZ or flat.Z), -1, 1)
      local rawAng = math.acos(lookDot) / dt
      if rawAng <= 25 then
        kin.angSpd = (kin.angSpd or 0) * 0.45 + rawAng * 0.55
      end
      kin.lastLookX, kin.lastLookZ = flat.X, flat.Z
      kin.lastDot = myHrp and (flat.X * toSurvX + flat.Z * toSurvZ) or nil
    end

    if a742pAntiSpinOn then
      local physAng = math.abs(h9.AssemblyAngularVelocity.Y)
      local effAngSpd = math.max(kin.angSpd or 0, (physAng <= 25) and physAng or 0)
      local sensX = math.clamp(tonumber(a742pAntiSpinSens) or 1, 0.2, 2.5)
      local maxCapX = 5.2 * math.clamp(sensX, 0.5, 2.5)
      local candX = (effAngSpd >= 0.75) and math.clamp((effAngSpd - 0.75) * 1.35 * sensX, 0, maxCapX) or 0
      if candX >= (kin.extraX or 0) - 0.05 and candX > 0 then
        kin.extraX = candX
        kin.peakX = candX
        kin.holdUntil = nowT + 0.18
      elseif nowT <= (kin.holdUntil or 0) then
        kin.extraX = math.max(candX, kin.peakX or kin.extraX or 0)
      elseif dtSampled then
        local decayed = math.max(candX, (kin.extraX or 0) * math.exp(-4.2 * dtSampled))
        kin.extraX = (decayed >= 0.05) and decayed or 0
        kin.peakX = kin.extraX
      end
    else
      kin.extraX = 0
      kin.peakX = 0
      kin.holdUntil = 0
    end

    local extraZ = 0
    local kVel = h9.AssemblyLinearVelocity
    local velAX, velAZ = kVel.X, kVel.Z
    if a742pZExpOn and myHrp then
      local velBX, velBZ = kin.velBX or 0, kin.velBZ or 0
      local kvx, kvz = velAX, velAZ
      if (velBX * velBX + velBZ * velBZ) > (velAX * velAX + velAZ * velAZ) then
        kvx, kvz = velBX, velBZ
      end
      local fwdSpd = kvx * flat.X + kvz * flat.Z
      local toSurvSpd = kvx * toSurvX + kvz * toSurvZ
      if fwdSpd < -1.5 or toSurvSpd < -1.5 then
        extraZ = math.clamp(math.min(fwdSpd, toSurvSpd) * 0.12 * (a742pZExpSens or 1), -2.2, 0)
      else
        local effSpd = math.min(fwdSpd, toSurvSpd)
        if effSpd > 1.5 then
          local sensZ = math.clamp(a742pZExpSens or 1, 0.2, 2.5)
          extraZ = math.clamp(effSpd * 0.14 * sensZ, 0, 4.2 * math.clamp(sensZ, 0.5, 2.0))
        end
      end
    end
    kin.extraZ = extraZ

    local extraX = a742pAntiSpinOn and (kin.extraX or 0) or 0
    local newX = math.max(2.0, baseW + extraX)
    local newZ = math.max(2.5, baseL + extraZ)
    local boxSize = Vector3.new(newX, baseY or 7, newZ)
    local pos = kPos + flat * ((zoff or -1.2) + 2 + (newZ - (baseZ or 8)) * 0.5)
    local boxCF = CFrame.lookAt(pos, pos + flat)
    local curDotNow = myHrp and (flat.X * toSurvX + flat.Z * toSurvZ) or nil
    local flatSpdNow = math.sqrt(velAX * velAX + velAZ * velAZ)
    return boxCF, boxSize, dist, curDotNow, flatSpdNow, extraZ, extraX
  end

  local function a742pEvalBoxNow(kb, bb, nowT, renderWire)
    local h9 = kb and kb:FindFirstChild("HumanoidRootPart")
    if not h9 then return end
    local myChar = localPlayer.Character
    local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local boxCF, boxSize, dist, curDot, flatSpd, extraZ, extraX =
      stepKillerBoxGeometry(kb, h9, bb.baseX, bb.baseY, bb.baseZ, bb.zoff, nowT, myHrp)
    bb.curX, bb.curZ = boxSize.X, boxSize.Z

    if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
      pcall(
        _G.__CS_BLK_LOG.boxStep,
        bb,
        myHrp and dist or nil,
        curDot,
        flatSpd,
        extraZ,
        extraX
      )
    end

    local activeEnd = bb.activeUntil or bb.untilT
    if nowT > activeEnd then
      if renderWire then
        local fadeAlpha = math.clamp((nowT - activeEnd) / math.max(0.05, (bb.untilT or activeEnd) - activeEnd), 0, 1)
        local wCol = bb.fired and VIS_GREEN or HB_NEON_CYAN
        drawNeonWireBox(boxCF, boxSize, wCol, 0.08 + 0.90 * fadeAlpha, 0.10)
      end
      return
    end

    local touches = evalBoxTouchOBB(boxCF, boxSize, myChar, myHrp)
    if touches and not bb.fired then
      bb.fired = true
      bb.firedAt = nowT
      A663_LOG("GEOM-FIRE", kb.Name, kb.Name, "hitbox")
      if v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.boxEnd, kb, bb, "FIRED")
      end
      task.spawn(f19, "swing", kb)
    end
    if renderWire then
      local wCol = (touches or bb.fired) and VIS_GREEN or HB_NEON_CYAN
      drawNeonWireBox(boxCF, boxSize, wCol, (touches or bb.fired) and 0.03 or 0.08, 0.12)
    end
  end

  local function a742pStepLoop()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoBlock or not a742pHitboxMode then
      hideAllHbWires()
      if a742pHeart then a742pHeart:Disconnect() a742pHeart = nil end
      return
    end
    hideAllHbWires()
    local now2 = os.clock()
    local hasActiveBox = false
    for kb, bb in pairs(a742pBoxes) do
      if not (kb and kb.Parent) or now2 > bb.untilT then
        if not bb.fired and v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
          pcall(_G.__CS_BLK_LOG.boxEnd, kb, bb, "NOFIRE")
        end
        a742pBoxes[kb] = nil
      else
        hasActiveBox = true
        a742pEvalBoxNow(kb, bb, now2, true)
      end
    end

    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if kf then
      local myChar = localPlayer.Character
      local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
      for _, k in ipairs(kf:GetChildren()) do
        if not a742pBoxes[k] then
          local h9 = k:FindFirstChild("HumanoidRootPart")
          if h9 then
            if not a742pShowWire and myHrp and (h9.Position - myHrp.Position).Magnitude > 25 then
              a742pKinematics[k] = nil
            else
              local specSz, specZoff = resolveKillerBoxSpec(k)
              local boxCF, boxSize = stepKillerBoxGeometry(k, h9, specSz.X, specSz.Y, specSz.Z, specZoff, now2, myHrp)
              if a742pShowWire then
                local touchesIdle = evalBoxTouchOBB(boxCF, boxSize, myChar, myHrp)
                drawNeonWireBox(boxCF, boxSize, touchesIdle and VIS_GREEN or Color3.fromRGB(0, 195, 255), touchesIdle and 0.04 or 0.18, 0.11)
              end
            end
          end
        end
      end
    end

    if not hasActiveBox and not a742pShowWire and not a742pAntiSpinOn and not a742pZExpOn then
      if a742pHeart then
        a742pHeart:Disconnect()
        a742pHeart = nil
      end
    end
  end

  a742pSyncLoop = function()
    local want = __PLUS_GEN_ALIVE and not _G.__CS_KILLED and autoBlock and a742pHitboxMode
      and (next(a742pBoxes) ~= nil or a742pShowWire or a742pAntiSpinOn or a742pZExpOn)
    if want then
      if not a742pHeart then
        a742pHeart = runService.RenderStepped:Connect(a742pStepLoop)
      end
    else
      hideAllHbWires()
      if a742pHeart then
        a742pHeart:Disconnect()
        a742pHeart = nil
      end
    end
  end

  function a742pSpawnBox(k)
    if not (k and k.Parent) then return end
    local hrp = k:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local a742pB, zoff, base = resolveKillerBoxSpec(k)
    local now = os.clock()
    local b = a742pBoxes[k]
    if b then
      if not b.fired and v2.get("a720Telemetry", false) and _G.__CS_BLK_LOG then
        pcall(_G.__CS_BLK_LOG.boxEnd, k, b, "NOFIRE")
      end
      b.baseX, b.baseY, b.baseZ = a742pB.X, a742pB.Y, a742pB.Z
      b.zoff = zoff
      b.activeUntil = now + 0.35
      b.untilT = now + 0.52
      b.minDist, b.maxExtraZ, b.maxExtraX, b.minDot, b.lastSpd = nil, nil, nil, nil, nil
      if b.firedAt and now - b.firedAt >= 0.5 then b.fired, b.firedAt = nil, nil end
      a742pEvalBoxNow(k, b, now, false)
      a742pSyncLoop()
      return
    end
    local newBox = {
      activeUntil = now + 0.35,
      untilT = now + 0.52,
      zoff = zoff,
      baseX = a742pB.X,
      baseY = a742pB.Y,
      baseZ = a742pB.Z,
      curX = a742pB.X * (a742pWidScale or 1),
      curZ = a742pB.Z * (a742pLenScale or 1),
      fired = nil,
      firedAt = nil,
    }
    a742pBoxes[k] = newBox
    A663_LOG("GEOM-BOX", base, k.Name, "hitbox")
    a742pEvalBoxNow(k, newBox, now, false)
    a742pSyncLoop()
  end

  function a742pClearBoxes()
    a742pBoxes = {}
    table.clear(a742pKinematics)
    hideAllHbWires()
    if a742pHeart then a742pHeart:Disconnect() a742pHeart = nil end
    if a742pFolder and a742pFolder.Parent then
      for _, c in ipairs(a742pFolder:GetChildren()) do c:Destroy() end
    end
    table.clear(hbWirePool)
  end

  local function isMainMenuOpen()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return false end
    if windUI and windUI.Unloaded then return false end
    return oceanUI.visible(a742pPreviewGui)
  end

  local abPrevRefs = nil
  local function placePreviewBeam(part, a, b, col, trans)
    local mag = (b - a).Magnitude
    if mag < 0.05 then part.Transparency = 1 return end
    part.Size = Vector3.new(0.16, 0.16, mag)
    part.CFrame = CFrame.lookAt((a + b) * 0.5, b)
    part.Color = col
    part.Transparency = trans
  end

  local function stepAbPreviewVisual(refs, t, doTxt)
    if not refs then return end
    local baseW = 5 * (a742pWidScale or 1)
    local baseL = 8 * (a742pLenScale or 1)
    local extraZ, zShift = 0, 0
    if a742pZExpOn and t > 0 then
      local simSpd = 26 * (0.55 + 0.45 * math.sin(t * 2.6))
      local sensZ = math.clamp(a742pZExpSens or 1, 0.2, 2.5)
      extraZ = math.clamp(simSpd * 0.14 * sensZ, 0, 4.2 * math.clamp(sensZ, 0.5, 2.0))
      zShift = -math.sin(t * 2.6) * 0.65
    end
    local extraX, yawFlick = 0, 0
    if a742pAntiSpinOn and t > 0 then
      yawFlick = math.sin(t * 5.2) * 0.55
      local simAngSpd = 0.85 + math.abs(math.cos(t * 5.2)) * 4.5
      local sensX = math.clamp(tonumber(a742pAntiSpinSens) or 1, 0.2, 2.5)
      local maxCapX = 5.2 * math.clamp(sensX, 0.5, 2.5)
      extraX = math.clamp((simAngSpd - 0.75) * 1.35 * sensX, 0, maxCapX)
    end
    local newX = math.max(2.0, baseW + extraX)
    local newZ = math.max(2.5, baseL + extraZ)
    local baseZPos = a742pHitboxMode and (4.2 + zShift) or 0.0
    local rigRootPos = Vector3.new(0, 3.0, baseZPos)
    local rigCF = CFrame.new(rigRootPos) * CFrame.Angles(0, yawFlick, 0)
    local lookFlat = rigCF.LookVector
    local swing = (t > 0) and (math.sin(t * 9) * 0.65) or 0

    refs.torso.CFrame = rigCF
    refs.head.CFrame = rigCF * CFrame.new(0, 1.6, 0)
    refs.lArm.CFrame = rigCF * CFrame.new(-1.5, 0.5, 0) * CFrame.Angles(swing, 0, 0) * CFrame.new(0, -0.5, 0)
    refs.rArm.CFrame = rigCF * CFrame.new(1.5, 0.5, 0) * CFrame.Angles(-swing, 0, 0) * CFrame.new(0, -0.5, 0)
    refs.lLeg.CFrame = rigCF * CFrame.new(-0.5, -1.0, 0) * CFrame.Angles(-swing, 0, 0) * CFrame.new(0, -1.0, 0)
    refs.rLeg.CFrame = rigCF * CFrame.new(0.5, -1.0, 0) * CFrame.Angles(swing, 0, 0) * CFrame.new(0, -1.0, 0)
    if refs.visor then refs.visor.CFrame = rigCF * CFrame.new(0, 1.7, -0.55) end
    if refs.chest then refs.chest.CFrame = rigCF * CFrame.new(0, 0.4, -0.52) end
    if refs.belt then refs.belt.CFrame = rigCF * CFrame.new(0, -0.7, 0) end

    if a742pHitboxMode then
      if refs.vpCam then
        refs.vpCam.CFrame = CFrame.lookAt(Vector3.new(11.5, 9.8, -8.5), Vector3.new(0, 2.7, 0.2))
      end
      refs.coneWingL.Transparency = 1
      refs.coneWingR.Transparency = 1
      for i = 1, #refs.coneArcs do refs.coneArcs[i].Transparency = 1 end
      local zoff = -2.0
      local basePos = rigRootPos + lookFlat * (zoff + 2 + (baseL - 8) / 2)
      local baseCF = CFrame.lookAt(basePos, basePos + lookFlat)
      local baseSz = Vector3.new(baseW, 7, baseL)
      refs.baseBox.Size = baseSz
      refs.baseBox.CFrame = baseCF
      refs.baseBox.Transparency = 0.88
      local wireCF, wireSz, wireCol = baseCF, baseSz, HB_NEON_CYAN
      if extraZ > 0.02 or extraX > 0.02 then
        local dynPos = rigRootPos + lookFlat * (zoff + 2 + (newZ - 8) / 2)
        local dynCF = CFrame.lookAt(dynPos, dynPos + lookFlat)
        local dynSz = Vector3.new(newX, 6.8, newZ)
        refs.dynBox.Size = dynSz
        refs.dynBox.CFrame = dynCF
        refs.dynBox.Transparency = 0.86
        wireCF, wireSz, wireCol = dynCF, dynSz, VIS_GREEN
      else
        refs.dynBox.Transparency = 1
      end
      if refs.coneRing and #refs.coneRing >= 12 then
        local hx, hy, hz = wireSz.X * 0.5, wireSz.Y * 0.5, wireSz.Z * 0.5
        local c1 = wireCF * Vector3.new(-hx, -hy, -hz)
        local c2 = wireCF * Vector3.new( hx, -hy, -hz)
        local c3 = wireCF * Vector3.new( hx, -hy,  hz)
        local c4 = wireCF * Vector3.new(-hx, -hy,  hz)
        local c5 = wireCF * Vector3.new(-hx,  hy, -hz)
        local c6 = wireCF * Vector3.new( hx,  hy, -hz)
        local c7 = wireCF * Vector3.new( hx,  hy,  hz)
        local c8 = wireCF * Vector3.new(-hx,  hy,  hz)
        placePreviewBeam(refs.coneRing[1], c1, c2, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[2], c2, c3, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[3], c3, c4, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[4], c4, c1, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[5], c5, c6, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[6], c6, c7, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[7], c7, c8, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[8], c8, c5, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[9], c1, c5, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[10], c2, c6, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[11], c3, c7, wireCol, 0.05)
        placePreviewBeam(refs.coneRing[12], c4, c8, wireCol, 0.05)
        for i = 13, #refs.coneRing do refs.coneRing[i].Transparency = 1 end
      end
      if doTxt then
        refs.hdr.Text = a742pPreviewOn and "HITBOX 3D PREVIEW (LIVE)" or "HITBOX 3D PREVIEW (STATIC)"
        refs.infoLbl1.Text = string.format("Base: %.1fW x %.1fL | Live: %.1fW x %.1fL", baseW, baseL, newX, newZ)
        refs.infoLbl2.Text = string.format("+Z (Speed): +%.2fst | +X (Spin): +%.2fst", extraZ, extraX)
      end
    else
      refs.baseBox.Transparency = 1
      refs.dynBox.Transparency = 1
      local coneR = math.clamp(tonumber(visionRange) or 13.5, 2.0, 25.0)
      local ringR = math.max(tonumber(circleRange) or 18.0, coneR + 1.0)
      local halfAng = math.rad(math.clamp(visionAngle or 85, 15, 200) * 0.5)
      local maxR = v8 and ringR or coneR
      local camDist = math.clamp(maxR * 1.15 + 4.0, 12.0, 38.0)
      if refs.vpCam then
        refs.vpCam.CFrame = CFrame.lookAt(Vector3.new(camDist * 0.62, camDist * 0.74, -camDist * 0.58), Vector3.new(0, 1.0, -coneR * 0.15))
      end
      local yPlane = 0.22
      local centerRing = Vector3.new(rigRootPos.X, yPlane, rigRootPos.Z)
      if refs.coneRing then
        local rN = #refs.coneRing
        if v8 then
          for i = 1, rN do
            local a0 = ((i - 1) / rN) * math.pi * 2
            local a1 = (i / rN) * math.pi * 2
            local p0 = centerRing + Vector3.new(math.cos(a0) * ringR, 0, math.sin(a0) * ringR)
            local p1 = centerRing + Vector3.new(math.cos(a1) * ringR, 0, math.sin(a1) * ringR)
            placePreviewBeam(refs.coneRing[i], p0, p1, VIS_PURPLE, 0.22)
          end
        else
          for i = 1, rN do refs.coneRing[i].Transparency = 1 end
        end
      end
      local apex = Vector3.new(rigRootPos.X, yPlane + 0.04, rigRootPos.Z)
      local segN = #refs.coneArcs
      if default then
        local wL = apex + visRotY(lookFlat, halfAng) * coneR
        local wR = apex + visRotY(lookFlat, -halfAng) * coneR
        placePreviewBeam(refs.coneWingL, apex, wL, VIS_GREEN, 0.08)
        placePreviewBeam(refs.coneWingR, apex, wR, VIS_GREEN, 0.08)
        for i = 1, segN do
          local a0 = -halfAng + (2 * halfAng) * ((i - 1) / segN)
          local a1 = -halfAng + (2 * halfAng) * (i / segN)
          placePreviewBeam(refs.coneArcs[i], apex + visRotY(lookFlat, a0) * coneR, apex + visRotY(lookFlat, a1) * coneR, VIS_GREEN, 0.08)
        end
      else
        refs.coneWingL.Transparency = 1
        refs.coneWingR.Transparency = 1
        for i = 1, segN do refs.coneArcs[i].Transparency = 1 end
      end
      if doTxt then
        refs.hdr.Text = a742pPreviewOn and "VISION CONE 3D PREVIEW (LIVE)" or "VISION CONE 3D PREVIEW (STATIC)"
        refs.infoLbl1.Text = string.format("Circle: %.1fst | Cone: %.1fst (%d deg)", ringR, coneR, math.floor((visionAngle or 85) + 0.5))
        refs.infoLbl2.Text = string.format("Cone Vis: %s | Circle Vis: %s | 0.30s Gate: ON", default and "ON" or "OFF", v8 and "ON" or "OFF")
      end
    end
  end

  local function ensureAbEmbeddedFrame()
    if abPrevRefs and abPrevRefs.mainFrame then return abPrevRefs end
    local mainFrame = Instance.new("Frame")
    mainFrame.Name = "ABEmbeddedPreview"
    mainFrame.Size = UDim2.new(1, 0, 0, 246)
    mainFrame.BackgroundColor3 = Color3.fromRGB(12, 13, 19)
    mainFrame.BackgroundTransparency = 0
    mainFrame.BorderSizePixel = 0
    a742pPreviewGui = mainFrame

    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 12)
    mainCorner.Parent = mainFrame

    local mainStroke = Instance.new("UIStroke")
    mainStroke.Color = Color3.fromRGB(72, 82, 130)
    mainStroke.Thickness = 1
    mainStroke.Parent = mainFrame

    local accent = Instance.new("Frame")
    accent.Name = "Accent"
    accent.Size = UDim2.fromOffset(3, 14)
    accent.Position = UDim2.fromOffset(10, 9)
    accent.BackgroundColor3 = Color3.fromRGB(120, 140, 255)
    accent.BorderSizePixel = 0
    accent.Parent = mainFrame
    local accentCorner = Instance.new("UICorner")
    accentCorner.CornerRadius = UDim.new(1, 0)
    accentCorner.Parent = accent

    local hdr = Instance.new("TextLabel")
    hdr.Name = "Header"
    hdr.Size = UDim2.new(1, -30, 0, 22)
    hdr.Position = UDim2.fromOffset(20, 5)
    hdr.BackgroundTransparency = 1
    hdr.Font = Enum.Font.GothamBold
    hdr.TextSize = 12
    hdr.TextXAlignment = Enum.TextXAlignment.Left
    hdr.TextColor3 = Color3.fromRGB(190, 202, 255)
    hdr.Text = "3D HITBOX & CONE PREVIEW"
    hdr.Parent = mainFrame

    local vpf = Instance.new("ViewportFrame")
    vpf.Name = "Viewport"
    vpf.Size = UDim2.new(1, -20, 0, 164)
    vpf.Position = UDim2.fromOffset(10, 30)
    vpf.BackgroundColor3 = Color3.fromRGB(20, 22, 34)
    vpf.BackgroundTransparency = 0
    vpf.BorderSizePixel = 0
    vpf.Ambient = Color3.fromRGB(150, 160, 190)
    vpf.LightColor = Color3.fromRGB(255, 244, 232)
    vpf.LightDirection = Vector3.new(-0.6, -1.6, -0.8)
    vpf.Parent = mainFrame

    local vpCorner = Instance.new("UICorner")
    vpCorner.CornerRadius = UDim.new(0, 8)
    vpCorner.Parent = vpf

    local vpGradient = Instance.new("UIGradient")
    vpGradient.Rotation = 90
    vpGradient.Color = ColorSequence.new(Color3.fromRGB(30, 34, 54), Color3.fromRGB(14, 15, 24))
    vpGradient.Parent = vpf

    local vpStroke = Instance.new("UIStroke")
    vpStroke.Color = Color3.fromRGB(48, 54, 86)
    vpStroke.Thickness = 1
    vpStroke.Parent = vpf

    local vpCam = Instance.new("Camera")
    vpCam.FieldOfView = 46
    vpCam.CFrame = CFrame.lookAt(Vector3.new(11.5, 9.8, -8.5), Vector3.new(0, 2.7, 0.2))
    vpCam.Parent = vpf
    vpf.CurrentCamera = vpCam

    local wm = Instance.new("WorldModel")
    wm.Parent = vpf

    local function makeVpPart(pName, sz, col, mat, trans, shape)
      local p = Instance.new("Part")
      p.Name = pName
      p.Anchored, p.CanCollide, p.CanQuery, p.CanTouch, p.CastShadow = true, false, false, false, false
      p.Size, p.Color, p.Material, p.Transparency = sz, col, mat or Enum.Material.SmoothPlastic, trans or 0
      if shape then p.Shape = shape end
      p.Parent = wm
      return p
    end

    local floorPart = makeVpPart("Floor", Vector3.new(44, 0.2, 48), Color3.fromRGB(26, 28, 42), Enum.Material.SmoothPlastic, 0)
    floorPart.CFrame = CFrame.new(0, -0.1, 0)
    for i = -4, 4 do
      local gx = makeVpPart("GridX" .. i, Vector3.new(0.06, 0.04, 44), Color3.fromRGB(70, 80, 130), Enum.Material.Neon, 0.72)
      gx.CFrame = CFrame.new(i * 5, 0.03, 0)
      local gz = makeVpPart("GridZ" .. i, Vector3.new(44, 0.04, 0.06), Color3.fromRGB(70, 80, 130), Enum.Material.Neon, 0.72)
      gz.CFrame = CFrame.new(0, 0.03, i * 5)
    end

    -- Training bot: same proportions as a character, different look.
    local head = makeVpPart("Head", Vector3.new(1.3, 1.3, 1.3), Color3.fromRGB(238, 241, 250), Enum.Material.Metal, 0, Enum.PartType.Ball)
    local visor = makeVpPart("Visor", Vector3.new(0.95, 0.32, 0.3), Color3.fromRGB(90, 220, 255), Enum.Material.Neon, 0.1)
    local torso = makeVpPart("Torso", Vector3.new(2, 2, 1), Color3.fromRGB(58, 66, 96), Enum.Material.Metal, 0)
    local chest = makeVpPart("Chest", Vector3.new(1.1, 0.5, 0.1), Color3.fromRGB(255, 150, 80), Enum.Material.Neon, 0.1)
    local belt = makeVpPart("Belt", Vector3.new(2.1, 0.22, 1.1), Color3.fromRGB(255, 150, 80), Enum.Material.Neon, 0.25)
    local lArm = makeVpPart("LeftArm", Vector3.new(1, 2, 1), Color3.fromRGB(226, 232, 246), Enum.Material.Metal, 0)
    local rArm = makeVpPart("RightArm", Vector3.new(1, 2, 1), Color3.fromRGB(226, 232, 246), Enum.Material.Metal, 0)
    local lLeg = makeVpPart("LeftLeg", Vector3.new(1, 2, 1), Color3.fromRGB(40, 45, 66), Enum.Material.Metal, 0)
    local rLeg = makeVpPart("RightLeg", Vector3.new(1, 2, 1), Color3.fromRGB(40, 45, 66), Enum.Material.Metal, 0)

    local baseBox = makeVpPart("BaseHitbox", Vector3.new(5, 7, 8), Color3.fromRGB(0, 100, 225), Enum.Material.SmoothPlastic, 0.776)
    local dynBox = makeVpPart("DynHitbox", Vector3.new(5, 6.8, 8), Color3.fromRGB(120, 140, 255), Enum.Material.Neon, 0.594)
    local coneWingL = makeVpPart("ConeWingL", Vector3.new(0.16, 0.16, 6), VIS_GREEN, Enum.Material.Neon, 1)
    local coneWingR = makeVpPart("ConeWingR", Vector3.new(0.16, 0.16, 6), VIS_GREEN, Enum.Material.Neon, 1)
    local coneArcs = {}
    for i = 1, 8 do
      coneArcs[i] = makeVpPart("ConeArc" .. i, Vector3.new(0.16, 0.16, 2), VIS_GREEN, Enum.Material.Neon, 1)
    end
    local coneRing = {}
    for i = 1, 16 do
      coneRing[i] = makeVpPart("ConeRing" .. i, Vector3.new(0.14, 0.14, 2), VIS_PURPLE, Enum.Material.Neon, 1)
    end

    local function makeChip(name, y, textColor)
      local chip = Instance.new("TextLabel")
      chip.Name = name
      chip.Size = UDim2.new(1, -20, 0, 20)
      chip.Position = UDim2.fromOffset(10, y)
      chip.BackgroundColor3 = Color3.fromRGB(24, 27, 42)
      chip.BackgroundTransparency = 0
      chip.Font = Enum.Font.GothamMedium
      chip.TextSize = 11
      chip.TextColor3 = textColor
      chip.Text = ""
      chip.Parent = mainFrame
      local chipCorner = Instance.new("UICorner")
      chipCorner.CornerRadius = UDim.new(0, 6)
      chipCorner.Parent = chip
      return chip
    end

    local infoLbl1 = makeChip("Info1", 199, Color3.fromRGB(215, 222, 250))
    infoLbl1.Text = "Base: 5.0W x 8.0L | Live: 5.0W x 8.0L"
    local infoLbl2 = makeChip("Info2", 222, Color3.fromRGB(150, 165, 215))
    infoLbl2.Text = "+Z (Speed): +0.00st | +X (Spin): +0.00st"

    abPrevRefs = {
      mainFrame = mainFrame, hdr = hdr, vpf = vpf, vpCam = vpCam,
      head = head, torso = torso, lArm = lArm, rArm = rArm, lLeg = lLeg, rLeg = rLeg,
      visor = visor, chest = chest, belt = belt,
      baseBox = baseBox, dynBox = dynBox, coneWingL = coneWingL, coneWingR = coneWingR, coneArcs = coneArcs, coneRing = coneRing,
      infoLbl1 = infoLbl1, infoLbl2 = infoLbl2,
    }
    stepAbPreviewVisual(abPrevRefs, 0, true)
    return abPrevRefs
  end

  if type(_G.__CS_BLK_LOG) == "table" then
    _G.__CS_BLK_LOG.refreshPose = function()
      if abPrevRefs then pcall(stepAbPreviewVisual, abPrevRefs, 0, true) end
    end
  end

  a742pSetPreview = function(on)
    if a742pPreviewConn then pcall(function() a742pPreviewConn:Disconnect() end) a742pPreviewConn = nil end
    if a742pPreviewDragConn then pcall(function() a742pPreviewDragConn:Disconnect() end) a742pPreviewDragConn = nil end
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then
      if a742pPreviewGui then pcall(function() a742pPreviewGui:Destroy() end) a742pPreviewGui = nil end
      abPrevRefs = nil
      return
    end
    local refs = ensureAbEmbeddedFrame()
    stepAbPreviewVisual(refs, 0, true)
    if not on or not isMainMenuOpen() then
      return
    end
    local txtAcc = 0.1
    a742pPreviewConn = runService.RenderStepped:Connect(function(dt)
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not a742pPreviewOn then
        a742pSetPreview(false)
        return
      end
      if not isMainMenuOpen() then return end
      txtAcc += (dt or 0.016)
      local doTxt = (txtAcc >= 0.08)
      if doTxt then txtAcc = 0 end
      stepAbPreviewVisual(refs, os.clock(), doTxt)
    end)
  end
  ensureAbEmbeddedFrame()
  a742pSetPreview(a742pPreviewOn)
end
walkSpeed3, jumpPower, autoRotate2 = nil
a724AimConn = nil

local function a724AimStep()
  if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then
    if a724AimConn then a724AimConn:Disconnect() a724AimConn = nil end
    return
  end

  if not v33 or not aimPunch or not (humanoid and humanoid.Parent and humanoid.Health > 0) or not (v45 and v45.Parent) or tick() - v34 > v10 then
    v33 = false
    a724RotLocks._aimTrack = nil
    if a724AimConn then a724AimConn:Disconnect() a724AimConn = nil end
    a724RotUnlock(humanoid, "punch")
    walkSpeed3, jumpPower, autoRotate2 = nil, nil, nil
    return
  end

  a724RotLock(humanoid, "punch")
  humanoid.AutoRotate = false
  pcall(function() v45.AssemblyAngularVelocity = Vector3.zero end)
  local players3 = workspaceService:FindFirstChild("Players")
  local killers5 = players3 and players3:FindFirstChild("Killers")

  if killers5 and v45 then
    local huge = math.huge
    local v123 = nil

    for index14, value19 in ipairs(killers5:GetChildren()) do
      local humanoidRootPart10 = value19:FindFirstChild("HumanoidRootPart")
      local kHum = value19:FindFirstChildOfClass("Humanoid")

      if humanoidRootPart10 and (not kHum or kHum.Health > 0) then
        local magnitude2 = (humanoidRootPart10.Position - v45.Position).Magnitude

        if magnitude2 < huge then
          huge = magnitude2
          v123 = humanoidRootPart10
        end
      end
    end

    if v123 then
      local v124 = punchPrediction
      local assemblyLinearVelocity = v123.AssemblyLinearVelocity

      local v125 = ((assemblyLinearVelocity.Magnitude > 0.5
              and v123.Position + assemblyLinearVelocity * (v124 / 60)
            or v123.Position)
          - v45.Position)
        * Vector3.new(1, 0, 1)

      if v125.Magnitude > 0.01 then
        v45.CFrame = CFrame.lookAt(v45.Position, v45.Position + v125.Unit)
      end
    end
  end
end

a724StartAimLoop = function()
  if a724AimConn or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
  a724AimConn = runService.RenderStepped:Connect(a724AimStep)
end

a724MainCharConn = localPlayer.CharacterAdded:Connect(function(character11)
  if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
  v33 = false
  stopHDTNow()
  if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.clearConeWatchers then pcall(_G.__CS_BLK_LOG.clearConeWatchers) end
  if a724AimConn then pcall(function() a724AimConn:Disconnect() end) a724AimConn = nil end
  a724RotUnlock(character11 and character11:FindFirstChildOfClass("Humanoid"), nil)
  task.delay(0.5, function()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    if localPlayer.Character ~= character11 or not (character11 and character11.Parent) then return end
    a724RotUnlock(character11:FindFirstChildOfClass("Humanoid"), nil)
    f18()
    f4(character11)
  end)
end)

if localPlayer.Character then
  f4(localPlayer.Character)
end

local dodgeM1Sec = (function()
  local killerDefTabbox = killerTab:AddRightTabbox("Killer Combat")
  return {
    dodge = killerDefTabbox:AddTab("Dodge"),
    abs = killerDefTabbox:AddTab("Anti-BS"),
    m1 = killerDefTabbox:AddTab("M1 Aim"),
  }
end)()

-- [A747] Anti Backstab (port) - event-driven | default OFF | full cleanup
do
  local ABS_SOUND_IDS = { ["134932463887703"] = true, ["101489994047160"] = true }
  local ABS_ANIM_IDS = { ["100725497418533"] = "Stab", ["89448354637442"] = "LungeStart" }
  local ABS_MODEL_NAME = "TwoTime"

  local abs = {
    on = v2.get("a747ABOn", false) and true or false,
    showRing = v2.get("a747ABRing", false) and true or false,
    range = math.clamp(tonumber(v2.get("a747ABRange", 27)) or 27, 10, 120),
    duration = math.clamp(tonumber(v2.get("a747ABDur", 0.8)) or 0.8, 0.15, 2),
    locked = false,
    gui = nil,
    hits = 0,
    myCharConn = nil,
    conns = {},
    soundConns = {},
    animConns = {},
    rings = {},
  }

  local absSession
  local scanThread
  local absWatch
  local absTurn
  local absFolder
  local absFolderToken
  local absFolderConns = {}

  local function absIsKiller()
    local ch = localPlayer and localPlayer.Character
    local p = ch and ch.Parent
    return p ~= nil and p.Name == "Killers" and ch:IsDescendantOf(workspace)
  end

  local function absTarget(model)
    local pl = workspace:FindFirstChild("Players")
    local sv = pl and pl:FindFirstChild("Survivors")
    return sv ~= nil and sv:IsDescendantOf(workspace) and model ~= nil
      and model:IsA("Model") and model.Parent == sv
      and (model.Name == ABS_MODEL_NAME or model:GetAttribute("CharacterName") == ABS_MODEL_NAME)
  end

  local function absLive(session)
    return session ~= nil and absSession == session and abs.on
      and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
      and localPlayer.Character == session.char and absIsKiller()
  end

  local function absTrack(c)
    if c then abs.conns[#abs.conns + 1] = c end
    return c
  end

  local function absDropTargets()
    absFolderToken = nil
    for _, c in ipairs(absFolderConns) do pcall(function() c:Disconnect() end) end
    table.clear(absFolderConns)
    absFolder = nil
    for _, c in pairs(abs.animConns) do pcall(function() c:Disconnect() end) end
    for _, c in pairs(abs.soundConns) do pcall(function() c:Disconnect() end) end
  end

  local function absDropConns()
    absWatch = nil
    if abs.myCharConn then
      pcall(function() abs.myCharConn:Disconnect() end)
      abs.myCharConn = nil
    end
    for _, c in ipairs(abs.conns) do pcall(function() c:Disconnect() end) end
    table.clear(abs.conns)
    absDropTargets()
  end

  local function absGui()
    if abs.gui and abs.gui.Parent then return abs.gui end
    local pg = localPlayer:FindFirstChild("PlayerGui")
    if not pg then return nil end
    abs.gui = Instance.new("ScreenGui")
    abs.gui.Name = "CSAbsGui"
    abs.gui.ResetOnSpawn = false
    abs.gui.DisplayOrder = 5
    abs.gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    abs.gui.Parent = pg
    return abs.gui
  end

  local function absLabel(show)
    pcall(function()
      local g = absGui()
      if not g then return end
      local lbl = g:FindFirstChild("AbsTaunt")
      if not lbl then
        lbl = Instance.new("TextLabel")
        lbl.Name = "AbsTaunt"
        lbl.Size = UDim2.new(0, 560, 0, 50)
        lbl.Position = UDim2.new(0.5, -280, 0.34, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = "At least they tried"
        lbl.TextColor3 = Color3.new(1, 1, 1)
        lbl.TextStrokeTransparency = 0.4
        lbl.TextStrokeColor3 = Color3.new(0, 0, 0)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 34
        lbl.TextTransparency = 1
        lbl.Parent = g
      end
      tweenService:Create(lbl, TweenInfo.new(show and 0.15 or 0.5), { TextTransparency = show and 0 or 1 }):Play()
    end)
  end

  local function absRing(model)
    if not abs.on or not abs.showRing or not absIsKiller() then return end
    if abs.rings[model] or not model or not model.Parent then return end
    if not players:GetPlayerFromCharacter(model) then return end
    local hrp = model:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local ring = Instance.new("Part")
    ring.Name = "CSAbsRing"
    ring.Shape = Enum.PartType.Cylinder
    ring.Size = Vector3.new(0.1, abs.range * 2, abs.range * 2)
    ring.CFrame = hrp.CFrame * CFrame.Angles(0, 0, math.rad(90))
    ring.Color = Color3.fromRGB(220, 50, 50)
    ring.Material = Enum.Material.ForceField
    ring.Transparency = 0.5
    ring.Anchored = false
    ring.CanCollide = false
    ring.CanTouch = false
    ring.CanQuery = false
    ring.CastShadow = false
    ring.Massless = true
    ring.Locked = true
    ring.Parent = hrp
    local w = Instance.new("WeldConstraint")
    w.Part0 = hrp
    w.Part1 = ring
    w.Parent = ring
    abs.rings[model] = ring
  end

  local function absRingOff(model)
    local r = abs.rings[model]
    if r then pcall(function() r:Destroy() end) end
    abs.rings[model] = nil
  end

  local function absRingsClear()
    for m in pairs(abs.rings) do absRingOff(m) end
  end

  local function absRingsResize()
    for _, r in pairs(abs.rings) do
      if r and r.Parent then r.Size = Vector3.new(0.1, abs.range * 2, abs.range * 2) end
    end
  end

  local function absNearestModel(pos, limit)
    if not pos then return nil end
    local pl = workspace:FindFirstChild("Players")
    local sv = pl and pl:FindFirstChild("Survivors")
    if not sv then return nil end
    local best, bestD = nil, limit or 14
    for _, model in ipairs(sv:GetChildren()) do
      if absTarget(model) then
        local hrp = model:FindFirstChild("HumanoidRootPart")
        if hrp then
          local d = (hrp.Position - pos).Magnitude
          if d < bestD then best, bestD = model, d end
        end
      end
    end
    return best
  end

  local function absFindModel(pos)
    if typeof(pos) == "Vector3" then return absNearestModel(pos) end
    local ch = localPlayer.Character
    local hrp = ch and ch:FindFirstChild("HumanoidRootPart")
    return hrp and absNearestModel(hrp.Position, abs.range) or nil
  end

  local absCatalogBuilt = false
  local function absHarvestCatalog()
    if absCatalogBuilt then return end
    absCatalogBuilt = true
    pcall(function()
      local assets = replicatedStorage:FindFirstChild("Assets")
      if not assets then return end
      local function extractIds(val, outTbl, tagVal, depth)
        if (depth or 0) > 3 or val == nil then return end
        if type(val) == "string" or type(val) == "number" then
          local num = tostring(val):match("%d+")
          if num then outTbl[num] = tagVal end
        elseif typeof(val) == "Instance" and (val:IsA("Animation") or val:IsA("Sound")) then
          local raw = val:IsA("Animation") and val.AnimationId or val.SoundId
          local num = tostring(raw):match("%d+")
          if num then outTbl[num] = tagVal end
        elseif type(val) == "table" then
          for _, subv in pairs(val) do extractIds(subv, outTbl, tagVal, (depth or 0) + 1) end
        end
      end
      local function harvestCfg(cfgMod)
        if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
        local ok, mod = pcall(require, cfgMod)
        if not (ok and type(mod) == "table") then return end
        if type(mod.Animations) == "table" then
          for k, v in pairs(mod.Animations) do
            local kl = tostring(k):lower()
            if kl:find("stab") or kl:find("lunge") or kl:find("dagger") then
              extractIds(v, ABS_ANIM_IDS, tostring(k), 0)
            end
          end
        end
        if type(mod.Sounds) == "table" then
          for k, v in pairs(mod.Sounds) do
            local kl = tostring(k):lower()
            if kl:find("stab") or kl:find("lunge") or kl:find("dagger") then
              extractIds(v, ABS_SOUND_IDS, true, 0)
            end
          end
        end
      end
      local surv = assets:FindFirstChild("Survivors")
      local ttBase = surv and surv:FindFirstChild(ABS_MODEL_NAME)
      if ttBase then harvestCfg(ttBase:FindFirstChild("Config")) end
      local skins = assets:FindFirstChild("Skins")
      local sSurv = skins and skins:FindFirstChild("Survivors")
      local ttSkins = sSurv and sSurv:FindFirstChild(ABS_MODEL_NAME)
      if ttSkins then
        for _, sk in ipairs(ttSkins:GetChildren()) do
          harvestCfg(sk:FindFirstChild("Config"))
        end
      end
    end)
  end

  local function absReleaseTurn()
    local turn = absTurn
    absTurn = nil
    if turn then
      if turn.thread and coroutine.running() ~= turn.thread then pcall(task.cancel, turn.thread) end
      pcall(function() a724RotUnlock(turn.hum, "abs") end)
    end
    abs.locked = false
    if abs.gui and abs.gui.Parent then absLabel(false) end
  end

  local function absTrigger(target)
    if not abs.on or abs.locked or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    if not absIsKiller() then return end
    local ch = localPlayer.Character
    local myRoot = ch and ch:FindFirstChild("HumanoidRootPart")
    if not myRoot then return end
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health <= 0 then return end
    local model
    if typeof(target) == "Instance" then
      model = target
    else
      model = absFindModel(target)
    end
    if not absTarget(model) or model == ch then return end
    local ttRoot = model:FindFirstChild("HumanoidRootPart")
    if not ttRoot or not ttRoot.Parent then return end
    if (myRoot.Position - ttRoot.Position).Magnitude > abs.range then return end
    local turn = { hum = hum, char = ch }
    absTurn = turn
    abs.locked = true
    abs.hits += 1
    absLabel(true)
    turn.thread = coroutine.create(function()
      pcall(function()
        if hum and hum.Parent then a724RotLock(hum, "abs") end
        local deadline = os.clock() + abs.duration
        local hp0 = hum and hum.Health
        while os.clock() < deadline and abs.on and __PLUS_GEN_ALIVE and not _G.__CS_KILLED do
          if absTurn ~= turn or localPlayer.Character ~= ch or not absIsKiller() or not absTarget(model) then break end
          local ch2 = localPlayer.Character
          local r2 = ch2 and ch2:FindFirstChild("HumanoidRootPart")
          local hum2 = ch2 and ch2:FindFirstChildOfClass("Humanoid")
          if hum2 ~= hum then break end
          if hp0 and hum2 and hum2.Health < hp0 - 0.5 then break end
          if not r2 or not ttRoot.Parent then break end
          local p2 = r2.Position
          local t2 = ttRoot.Position
          local flat = Vector3.new(t2.X - p2.X, 0, t2.Z - p2.Z)
          if flat.Magnitude < 0.05 then break end
          if hum2 then a724RotLock(hum2, "abs") end
          r2.CFrame = CFrame.lookAt(p2, Vector3.new(t2.X, p2.Y, t2.Z))
          runService.RenderStepped:Wait()
        end
      end)
      if absTurn == turn then absReleaseTurn() end
    end)
    task.spawn(turn.thread)
  end

  local function absOwned(model, owner, session)
    return absLive(session) and absTarget(model) and abs.animConns[model] == owner
  end

  local function absCheckSound(snd, model, owner, session)
    if not absOwned(model, owner, session) or not snd:IsDescendantOf(model) then return end
    local ok, id = pcall(function() return snd.SoundId:match("%d+") end)
    if ok and id and ABS_SOUND_IDS[id] then absTrigger(model) end
  end

  local function absBindSound(snd, model, owner, session)
    if not absOwned(model, owner, session) then return end
    if not (snd and snd:IsA("Sound") and snd:IsDescendantOf(model)) or abs.soundConns[snd] then return end
    local cId, cPlay, cPlaying, cAnc
    local entry = { owner = owner }
    local function dropSnd()
      if abs.soundConns[snd] == entry then abs.soundConns[snd] = nil end
      if cId then pcall(function() cId:Disconnect() end) cId = nil end
      if cPlay then pcall(function() cPlay:Disconnect() end) cPlay = nil end
      if cPlaying then pcall(function() cPlaying:Disconnect() end) cPlaying = nil end
      if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
    end
    entry.Disconnect = dropSnd
    abs.soundConns[snd] = entry
    cId = snd:GetPropertyChangedSignal("SoundId"):Connect(function()
      if snd.IsPlaying then absCheckSound(snd, model, owner, session) end
    end)
    cPlay = snd.Played:Connect(function() absCheckSound(snd, model, owner, session) end)
    cPlaying = snd:GetPropertyChangedSignal("IsPlaying"):Connect(function()
      if snd.IsPlaying then absCheckSound(snd, model, owner, session) end
    end)
    cAnc = snd.AncestryChanged:Connect(function()
      if not snd:IsDescendantOf(model) then dropSnd() end
    end)
    if snd.IsPlaying then absCheckSound(snd, model, owner, session) end
  end

  local function absScanSounds(model, owner, session)
    for _, d in ipairs(model:GetDescendants()) do
      if d:IsA("Sound") then absBindSound(d, model, owner, session) end
    end
  end

  local function absHookModel(model)
    local session = absSession
    if not absLive(session) or not absTarget(model) then return end
    if abs.showRing then absRing(model) else absRingOff(model) end
    if abs.animConns[model] then return end
    local hum = model:FindFirstChildOfClass("Humanoid")
    local animator = hum and hum:FindFirstChildOfClass("Animator")
    if not animator then return end
    local owner = {}
    local cAnim, cDesc, cAnc
    owner.Disconnect = function()
      if abs.animConns[model] == owner then abs.animConns[model] = nil end
      if cAnim then pcall(function() cAnim:Disconnect() end) cAnim = nil end
      if cDesc then pcall(function() cDesc:Disconnect() end) cDesc = nil end
      if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
      for _, entry in pairs(abs.soundConns) do
        if entry.owner == owner then entry:Disconnect() end
      end
      absRingOff(model)
    end
    abs.animConns[model] = owner
    cAnim = animator.AnimationPlayed:Connect(function(track)
      if not absOwned(model, owner, session) then return end
      local ok, aid = pcall(function() return track.Animation.AnimationId end)
      local num = ok and aid and aid:match("%d+")
      if num and ABS_ANIM_IDS[num] then absTrigger(model) end
    end)
    cDesc = model.DescendantAdded:Connect(function(d)
      if d:IsA("Sound") then task.defer(absBindSound, d, model, owner, session) end
    end)
    cAnc = model.AncestryChanged:Connect(function()
      if not absTarget(model) then owner:Disconnect() end
    end)
    absScanSounds(model, owner, session)
  end

  local function absScanTick()
    local session = absSession
    if not absLive(session) then return end
    local pl = workspace:FindFirstChild("Players")
    local sv = pl and pl:FindFirstChild("Survivors")
    if absFolder ~= sv then
      absDropTargets()
      absRingsClear()
      absFolder = sv
      if sv then
        local folderToken = {}
        absFolderToken = folderToken
        absFolderConns[#absFolderConns + 1] = sv.ChildAdded:Connect(function(model)
          task.delay(0.15, function()
            if absLive(session) and absFolderToken == folderToken and model.Parent == sv then pcall(absHookModel, model) end
          end)
        end)
        absFolderConns[#absFolderConns + 1] = sv.ChildRemoved:Connect(function(model)
          if absFolderToken ~= folderToken or model.Parent == sv then return end
          local owner = abs.animConns[model]
          if owner then owner:Disconnect() end
          absRingOff(model)
        end)
        absFolderConns[#absFolderConns + 1] = sv.AncestryChanged:Connect(function()
          if absFolderToken == folderToken and (sv.Parent ~= workspace:FindFirstChild("Players") or not sv:IsDescendantOf(workspace)) then
            absDropTargets()
            absRingsClear()
          end
        end)
      end
    end
    for model, owner in pairs(abs.animConns) do
      if not absTarget(model) then owner:Disconnect() end
    end
    if sv then
      for _, model in ipairs(sv:GetChildren()) do pcall(absHookModel, model) end
    end
    if not abs.showRing then
      absRingsClear()
    else
      for model, ring in pairs(abs.rings) do
        if not absTarget(model) or not ring.Parent or not players:GetPlayerFromCharacter(model) then absRingOff(model) end
      end
    end
  end

  local function absStopScan()
    absSession = nil
    if scanThread then pcall(task.cancel, scanThread) scanThread = nil end
    absDropTargets()
    absRingsClear()
    absReleaseTurn()
  end

  local function absStartScan()
    local session = absSession
    if not absLive(session) or scanThread then return end
    local worker
    worker = coroutine.create(function()
      while absLive(session) do
        pcall(absScanTick)
        task.wait(1)
      end
      if scanThread == worker then scanThread = nil end
    end)
    scanThread = worker
    task.spawn(worker)
  end

  local function absSyncRole()
    local ch = localPlayer.Character
    if not abs.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not absIsKiller() then
      absStopScan()
      return
    end
    if absSession and absSession.char == ch then absStartScan() return end
    absStopScan()
    absSession = { char = ch }
    absStartScan()
  end

  local function absBindMyChar(ch)
    if abs.myCharConn then pcall(function() abs.myCharConn:Disconnect() end) abs.myCharConn = nil end
    local watch = absWatch
    if ch then
      abs.myCharConn = ch.AncestryChanged:Connect(function()
        if absWatch == watch and localPlayer.Character == ch then
          absStopScan()
          absSyncRole()
        end
      end)
    end
    absSyncRole()
  end

  local function absStart()
    if not abs.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    if absWatch then
      if absWatch.ready then absSyncRole() end
      return
    end
    local watch = {}
    absWatch = watch
    absHarvestCatalog()
    if absWatch ~= watch or not abs.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    watch.ready = true
    absTrack(localPlayer:GetPropertyChangedSignal("Character"):Connect(function()
      if absWatch == watch then absBindMyChar(localPlayer.Character) end
    end))
    absBindMyChar(localPlayer.Character)
  end

  local function absStop()
    abs.on = false
    absStopScan()
    absDropConns()
    pcall(function()
      if abs.gui then abs.gui:Destroy() end
      abs.gui = nil
    end)
  end

  rawset(_G, "CS_ABS", {
    on = function() return abs.on end,
    ring = function() return abs.showRing end,
    locked = function() return abs.locked end,
    hits = function() return abs.hits end,
    range = function() return abs.range end,
    duration = function() return abs.duration end,
    rings = function()
      local n = 0
      for _ in pairs(abs.rings) do n += 1 end
      return n
    end,
    set = function(v)
      v2.set("a747ABOn", v and true or false)
      if v then abs.on = true absStart() else absStop() end
      return abs.on
    end,
    setRing = function(v)
      abs.showRing = v and true or false
      v2.set("a747ABRing", abs.showRing)
      if not abs.showRing or not abs.on or not absIsKiller() then
        absRingsClear()
      else
        pcall(absScanTick)
      end
      return abs.showRing
    end,
    setRange = function(n)
      abs.range = math.clamp(tonumber(n) or abs.range, 10, 120)
      v2.set("a747ABRange", abs.range)
      absRingsResize()
      return abs.range
    end,
    setDuration = function(n)
      abs.duration = math.clamp(tonumber(n) or abs.duration, 0.15, 2)
      v2.set("a747ABDur", abs.duration)
      return abs.duration
    end,
    stop = function() absStop() end,
    trigger = function(target) pcall(absTrigger, target) end,
    dbg = function()
      local n = 0
      for _ in pairs(abs.rings) do n += 1 end
      return string.format("on=%s ring=%s killer=%s locked=%s rings=%d range=%.0f dur=%.1f hits=%d model=%s",
        tostring(abs.on), tostring(abs.showRing), tostring(absIsKiller()), tostring(abs.locked), n, abs.range, abs.duration, abs.hits, ABS_MODEL_NAME)
    end,
  })

  -- boot purge: don rac cua lan chay truoc (thu hep pham vi quet nhan vat, xoa bo 30.000 objects)
  pcall(function()
    local pf = workspaceService:FindFirstChild("Players")
    local rootsToScan = { pf, localPlayer and localPlayer.Character }
    for _, root in ipairs(rootsToScan) do
      if root then
        for _, d in ipairs(root:GetDescendants()) do
          if d:IsA("Part") and d.Name == "CSAbsRing" then d:Destroy() end
        end
      end
    end
    local pg0 = localPlayer:FindFirstChild("PlayerGui")
    if pg0 then
      for _, nm in ipairs({ "CSAbsGui", "AbsGui" }) do
        local old = pg0:FindFirstChild(nm)
        if old then old:Destroy() end
      end
    end
  end)

  local absSec = dodgeM1Sec.abs
  CFG_UI["AbsOn"] = absSec:AddToggle("AbsOn", {
    Text = "Anti Backstab",
    Default = abs.on,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_ABS.set(v) end)
    end,
  })
  CFG_UI["AbsRing"] = absSec:AddToggle("AbsRing", {
    Text = "Show Range Circle",
    Default = abs.showRing,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_ABS.setRing(v) end)
    end,
  })
  CFG_UI["AbsRange"] = absSec:AddSlider("AbsRange", {
    Text = "Detection Range",
    Min = 10,
    Max = 120,
    Default = abs.range,
    Rounding = 0,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_ABS.setRange(n) end)
    end,
  })
  CFG_UI["AbsDur"] = absSec:AddSlider("AbsDur", {
    Text = "Look Duration (s)",
    Min = 0.15,
    Max = 2.0,
    Default = abs.duration,
    Rounding = 2,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_ABS.setDuration(n) end)
    end,
  })

  if abs.on then task.defer(absStart) end
end

-- [A750] Auto Dodge (Slasher Raging Pace / John Doe 404 Error) - Dynamic Skin Catalog | Zero-Delay Local Animator Mount | Default OFF | Full Cleanup
do
  local autoDodge = {
    on = v2.get("a750DodgeOn", false) and true or false,
    meleeRadius = math.clamp(tonumber(v2.get("a750DodgeMelee", 18)) or 18, 8, 30),
    chanceRadius = math.clamp(tonumber(v2.get("a750DodgeChance", 75)) or 75, 30, 100),
    facingCheck = v2.get("a750DodgeFacing", false) and true or false,
    showNotif = v2.get("a750DodgeNotif", true) and true or false,
    debounce = math.clamp(tonumber(v2.get("a750DodgeCd", 1.0)) or 1.0, 0.5, 3.0),
    lastFired = 0,
    hits = 0,
    conns = {},
    survConns = {},
    gui = nil,
    catalogBuilt = false,
  }

  local STUN_ANIMS = {
    -- Fallback base IDs measured live (docId canon)
    ["87259391926321"] = { char = "Guest1337", skill = "Punch" },
    ["116618003477002"] = { char = "Shedletsky", skill = "Slash" },
    ["100725497418533"] = { char = "TwoTime", skill = "Stab" },
    ["89448354637442"] = { char = "TwoTime", skill = "LungeStart" },
    ["133491532453922"] = { char = "Chance", skill = "AimGun" },
    ["90499469533503"] = { char = "Chance", skill = "GunFire" },
  }

  local STUN_SOUNDS = {
    -- Fallback base sound IDs measured live
    ["133398613783505"] = { char = "Guest1337", skill = "Punch" },
    ["13471740561"] = { char = "Guest1337", skill = "CriticalPunch" },
    ["609342351"] = { char = "Guest1337", skill = "PunchWindup" },
    ["12222208"] = { char = "Shedletsky", skill = "Slash" },
    ["134932463887703"] = { char = "TwoTime", skill = "Stab" },
    ["101489994047160"] = { char = "TwoTime", skill = "CrouchStab" },
    ["139012439429121"] = { char = "Chance", skill = "GunWindUp" },
    ["121120408563206"] = { char = "Chance", skill = "GunFire" },
  }

  local function chanceMisfire(charName, key)
    if charName ~= "Chance" then return false end
    local name = tostring(key):lower()
    return name:find("fail", 1, true) ~= nil or name:find("explode", 1, true) ~= nil
      or name:find("explos", 1, true) ~= nil or name:find("reload", 1, true) ~= nil
      or name:find("click", 1, true) ~= nil
  end

  local function buildDynamicCatalog()
    if autoDodge.catalogBuilt then return end
    autoDodge.catalogBuilt = true
    pcall(function()
      local rs = game:GetService("ReplicatedStorage")
      local assets = rs:FindFirstChild("Assets")
      if not assets then return end

      local function extractStunIds(val, outTbl, infoObj, depth)
        if (depth or 0) > 3 or val == nil then return end
        if type(val) == "string" or type(val) == "number" then
          local num = tostring(val):match("%d+")
          if num then outTbl[num] = infoObj end
        elseif typeof(val) == "Instance" and (val:IsA("Animation") or val:IsA("Sound")) then
          local rawId = val:IsA("Animation") and val.AnimationId or val.SoundId
          local num = tostring(rawId):match("%d+")
          if num then outTbl[num] = infoObj end
        elseif type(val) == "table" then
          for key, subv in pairs(val) do
            if not chanceMisfire(infoObj.char, key) then
              extractStunIds(subv, outTbl, infoObj, (depth or 0) + 1)
            end
          end
        end
      end

      local function harvest(cfgMod, sName)
        if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
        local ok, mod = pcall(require, cfgMod)
        if not (ok and type(mod) == "table") then return end
        if type(mod.Animations) == "table" then
          for aKey, aVal in pairs(mod.Animations) do
            local ks = tostring(aKey)
            if not chanceMisfire(sName, ks) and (ks:find("Punch") or ks:find("Slash") or ks:find("Stab") or ks:find("Lunge") or ks:find("AimGun") or ks:find("GunFire") or ks:find("Hatchet") or ks:find("Axe")) then
              extractStunIds(aVal, STUN_ANIMS, { char = sName, skill = ks }, 0)
            end
          end
        end
        if type(mod.Sounds) == "table" then
          for sKey, sVal in pairs(mod.Sounds) do
            local ks = tostring(sKey)
            if not chanceMisfire(sName, ks) and (ks:find("Punch") or ks:find("Slash") or ks:find("Stab") or ks:find("Gun") or ks:find("Hatchet") or ks:find("Axe")) then
              extractStunIds(sVal, STUN_SOUNDS, { char = sName, skill = ks }, 0)
            end
          end
        end
      end

      -- Scan base survivors (Guest1337, Shedletsky, TwoTime, Chance, JaneDoe)
      local bSurv = assets:FindFirstChild("Survivors")
      if bSurv then
        for _, sName in ipairs({ "Guest1337", "Shedletsky", "TwoTime", "Chance", "JaneDoe" }) do
          local f = bSurv:FindFirstChild(sName)
          if f then harvest(f:FindFirstChild("Config"), sName) end
        end
      end

      -- Scan all skins
      local sFolder = assets:FindFirstChild("Skins") and assets.Skins:FindFirstChild("Survivors")
      if sFolder then
        for _, sName in ipairs({ "Guest1337", "Shedletsky", "TwoTime", "Chance", "JaneDoe" }) do
          local charSkins = sFolder:FindFirstChild(sName)
          if charSkins then
            for _, sk in ipairs(charSkins:GetChildren()) do
              harvest(sk:FindFirstChild("Config"), sName)
            end
          end
        end
      end    end)
  end

  local function showDodgeBanner(txt)
    if not autoDodge.showNotif then return end
    pcall(function()
      local pg = localPlayer:FindFirstChild("PlayerGui")
      if not pg then return end
      if not autoDodge.gui or not autoDodge.gui.Parent then
        autoDodge.gui = Instance.new("ScreenGui")
        autoDodge.gui.Name = "CSDodgeGui"
        autoDodge.gui.ResetOnSpawn = false
        autoDodge.gui.DisplayOrder = 6
        autoDodge.gui.Parent = pg
      end
      local f = autoDodge.gui:FindFirstChild("Banner")
      if not f then
        f = Instance.new("Frame")
        f.Name = "Banner"
        f.AnchorPoint = Vector2.new(0.5, 0)
        f.Position = UDim2.new(0.5, 0, 0, 75)
        f.Size = UDim2.new(0, 320, 0, 32)
        f.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
        f.BackgroundTransparency = 0.2
        f.BorderSizePixel = 0
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 6)
        corner.Parent = f
        local stroke = Instance.new("UIStroke")
        stroke.Name = "Stroke"
        stroke.Color = Color3.fromRGB(255, 200, 50)
        stroke.Thickness = 1.5
        stroke.Parent = f
        local lbl = Instance.new("TextLabel")
        lbl.Name = "Text"
        lbl.Size = UDim2.new(1, 0, 1, 0)
        lbl.BackgroundTransparency = 1
        lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 13
        lbl.Parent = f
        f.Parent = autoDodge.gui
      end
      local tLbl = f:FindFirstChild("Text")
      if tLbl then tLbl.Text = txt end
      autoDodge.bannerSeq = (autoDodge.bannerSeq or 0) + 1
      local mySeq = autoDodge.bannerSeq
      f.Visible = true
      task.delay(1.8, function()
        if autoDodge.bannerSeq == mySeq and f and f.Parent then f.Visible = false end
      end)
    end)
  end

  local function tryAutoDodge(info, sModel)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not autoDodge.on then return end
    local myChar = localPlayer.Character
    if not (myChar and myChar.Parent and myChar.Parent.Name == "Killers") then return end
    local myHum = myChar:FindFirstChildOfClass("Humanoid")
    if not (myHum and myHum.Health > 0) then return end

    -- Determine killer ability
    local kBase = tostring(myChar:GetAttribute("CharacterName") or myChar.Name):gsub("^[!#]", "")
    local abilityName, payload = nil, nil
    if kBase == "Slasher" then
      abilityName = "RagingPace"
      payload = buffer.fromstring("\3\n\0\0\0RagingPace")
    elseif kBase == "JohnDoe" or kBase == "JoshDoe" then
      abilityName = "404Error"
      payload = buffer.fromstring("\3\8\0\0\000404Error")
    else
      return
    end

    -- Debounce
    local nowT = os.clock()
    if nowT - autoDodge.lastFired < autoDodge.debounce then return end

    -- Cooldown check via UI
    local pg = localPlayer:FindFirstChild("PlayerGui")
    local mu = pg and pg:FindFirstChild("MainUI")
    local ac = mu and mu:FindFirstChild("AbilityContainer")
    local btn = ac and ac:FindFirstChild(abilityName)
    local cdLbl = btn and btn:FindFirstChild("CooldownTime")
    if cdLbl and cdLbl:IsA("TextLabel") then
      local cdTxt = cdLbl.Text
      if cdTxt ~= "" and cdTxt ~= "0" and cdTxt ~= "0.0" then
        local cdVal = tonumber(cdTxt:match("[%d%.]+"))
        if not cdVal or cdVal > 0 then return end
      end
    end

    -- Range check
    local myRoot = myChar:FindFirstChild("HumanoidRootPart")
    local sRoot = sModel and sModel:FindFirstChild("HumanoidRootPart")
    if not (myRoot and sRoot) then return end

    local dist = (myRoot.Position - sRoot.Position).Magnitude
    local isChance = (info.char == "Chance" or (info.skill and info.skill:find("Gun")))
    local maxDist = isChance and autoDodge.chanceRadius or autoDodge.meleeRadius
    if dist > maxDist then return end

    -- Facing check (optional)
    if autoDodge.facingCheck then
      local toKiller = (myRoot.Position - sRoot.Position).Unit
      local look = sRoot.CFrame.LookVector
      if look:Dot(toKiller) < 0.15 then return end
    end

    -- Fire ability
    autoDodge.lastFired = nowT
    autoDodge.hits += 1
    if remoteEvent then
      remoteEvent:FireServer("UseActorAbility", { [1] = payload })
    end

    if v2.get("a720Telemetry", false) then
      Host.mute(string.format("[CS] * AutoDodge fired: %s vs %s %s (dist=%.1f)", abilityName, tostring(info.char), tostring(info.skill), dist))
    end
    showDodgeBanner(string.format("* Auto Dodge: %s vs %s (%s)", abilityName, tostring(info.char), tostring(info.skill)))
  end

  local dodgeSession
  local dodgeScanThread
  local dodgeWatch
  local dodgeCharConn
  local dodgeRoleConn
  local hookedSvFolder
  local dodgeFolderToken
  local dodgeBootPending = true

  local function dodgeIsKiller()
    local ch = localPlayer.Character
    return ch ~= nil and ch.Parent ~= nil and ch.Parent.Name == "Killers" and ch:IsDescendantOf(workspace)
  end

  local function dodgeLive(session)
    return session ~= nil and dodgeSession == session and autoDodge.on
      and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
      and localPlayer.Character == session.char and dodgeIsKiller()
  end

  local function dodgeTarget(model)
    local pl = workspace:FindFirstChild("Players")
    local sv = pl and pl:FindFirstChild("Survivors")
    return sv ~= nil and sv:IsDescendantOf(workspace) and model ~= nil
      and model:IsA("Model") and model.Parent == sv
  end

  local function unhookSurvivor(model)
    local conns = autoDodge.survConns[model]
    autoDodge.survConns[model] = nil
    if conns then
      for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    end
  end

  local function hookSurvivor(model)
    local session = dodgeSession
    if not dodgeLive(session) or not dodgeTarget(model) or autoDodge.survConns[model] then return end
    local conns = {}
    autoDodge.survConns[model] = conns
    local function owned()
      return dodgeLive(session) and dodgeTarget(model) and autoDodge.survConns[model] == conns
    end
    local sndConns = {}
    conns[#conns + 1] = {
      Disconnect = function()
        for _, dropFn in pairs(sndConns) do pcall(dropFn) end
      end,
    }
    local function checkSound(d)
      if not owned() or not d:IsDescendantOf(model) then return end
      local num = d.SoundId and tostring(d.SoundId):match("%d+")
      if num and STUN_SOUNDS[num] then tryAutoDodge(STUN_SOUNDS[num], model) end
    end
    local function bindSurvSound(d)
      if not owned() or not (d and d:IsA("Sound") and d:IsDescendantOf(model)) or sndConns[d] then return end
      local cPlay, cPlaying, cId, cAnc
      local function dropSnd()
        sndConns[d] = nil
        if cPlay then pcall(function() cPlay:Disconnect() end) cPlay = nil end
        if cPlaying then pcall(function() cPlaying:Disconnect() end) cPlaying = nil end
        if cId then pcall(function() cId:Disconnect() end) cId = nil end
        if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
      end
      sndConns[d] = dropSnd
      cPlay = d.Played:Connect(function() checkSound(d) end)
      cPlaying = d:GetPropertyChangedSignal("IsPlaying"):Connect(function()
        if d.IsPlaying then checkSound(d) end
      end)
      cId = d:GetPropertyChangedSignal("SoundId"):Connect(function()
        if d.IsPlaying then checkSound(d) end
      end)
      cAnc = d.AncestryChanged:Connect(function()
        if not d:IsDescendantOf(model) then dropSnd() end
      end)
      if d.IsPlaying then checkSound(d) end
    end
    for _, d in ipairs(model:GetDescendants()) do
      if d:IsA("Sound") then bindSurvSound(d) end
    end
    conns[#conns + 1] = model.DescendantAdded:Connect(function(d)
      if d:IsA("Sound") then task.defer(bindSurvSound, d) end
    end)
    conns[#conns + 1] = model.AncestryChanged:Connect(function()
      if not dodgeTarget(model) and autoDodge.survConns[model] == conns then unhookSurvivor(model) end
    end)
    local mountThread = coroutine.create(function()
      if not owned() then return end
      local hum = model:FindFirstChildOfClass("Humanoid") or model:WaitForChild("Humanoid", 5)
      if not owned() or not (hum and hum.Parent == model) then return end
      local an = hum and (hum:FindFirstChildOfClass("Animator") or hum:WaitForChild("Animator", 5))
      if not owned() or not (an and an.Parent == hum and hum.Parent == model) then return end
      conns[#conns + 1] = an.AnimationPlayed:Connect(function(track)
        if not owned() then return end
        local aid = track and track.Animation and track.Animation.AnimationId
        local num = aid and tostring(aid):match("%d+")
        if num and STUN_ANIMS[num] then tryAutoDodge(STUN_ANIMS[num], model) end
      end)
    end)
    conns[#conns + 1] = { Disconnect = function() pcall(task.cancel, mountThread) end }
    task.spawn(mountThread)
  end

  local function dodgeDropTargets()
    dodgeFolderToken = nil
    hookedSvFolder = nil
    for _, key in ipairs({ "svChildAdded", "svChildRemoved", "svAncestry" }) do
      local c = autoDodge.conns[key]
      autoDodge.conns[key] = nil
      if c then pcall(function() c:Disconnect() end) end
    end
    for model in pairs(autoDodge.survConns) do unhookSurvivor(model) end
  end

  local function bindDodgeSurvivorsFolder(sv)
    local session = dodgeSession
    if not dodgeLive(session) then return end
    if not (sv and sv.Parent and sv:IsDescendantOf(workspace)) then
      dodgeDropTargets()
      return
    end
    if hookedSvFolder ~= sv then
      dodgeDropTargets()
      hookedSvFolder = sv
      local folderToken = {}
      dodgeFolderToken = folderToken
      autoDodge.conns["svChildAdded"] = sv.ChildAdded:Connect(function(model)
        task.wait(0.1)
        if dodgeLive(session) and dodgeFolderToken == folderToken and model.Parent == sv then pcall(hookSurvivor, model) end
      end)
      autoDodge.conns["svChildRemoved"] = sv.ChildRemoved:Connect(function(model)
        if dodgeFolderToken == folderToken and model.Parent ~= sv then unhookSurvivor(model) end
      end)
      autoDodge.conns["svAncestry"] = sv.AncestryChanged:Connect(function()
        if dodgeFolderToken == folderToken and (sv.Parent ~= workspace:FindFirstChild("Players") or not sv:IsDescendantOf(workspace)) then dodgeDropTargets() end
      end)
    end
    for model in pairs(autoDodge.survConns) do
      if not dodgeTarget(model) then unhookSurvivor(model) end
    end
    for _, model in ipairs(sv:GetChildren()) do pcall(hookSurvivor, model) end
  end

  local function dodgeStopScan()
    dodgeSession = nil
    if dodgeScanThread then pcall(task.cancel, dodgeScanThread) dodgeScanThread = nil end
    dodgeDropTargets()
  end

  local function dodgeSyncRole()
    local ch = localPlayer.Character
    if not autoDodge.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not dodgeIsKiller() then
      dodgeStopScan()
      return
    end
    if dodgeSession and dodgeSession.char == ch and dodgeScanThread then return end
    dodgeStopScan()
    local session = { char = ch }
    dodgeSession = session
    local worker
    worker = coroutine.create(function()
      while dodgeLive(session) do
        pcall(function()
          local pl = workspace:FindFirstChild("Players")
          bindDodgeSurvivorsFolder(pl and pl:FindFirstChild("Survivors"))
        end)
        task.wait(2.0)
      end
      if dodgeScanThread == worker then dodgeScanThread = nil end
    end)
    dodgeScanThread = worker
    task.spawn(worker)
  end

  local function dodgeBindMyChar(ch)
    if dodgeCharConn then pcall(function() dodgeCharConn:Disconnect() end) dodgeCharConn = nil end
    local watch = dodgeWatch
    if ch then
      dodgeCharConn = ch.AncestryChanged:Connect(function()
        if dodgeWatch == watch and localPlayer.Character == ch then
          dodgeStopScan()
          dodgeSyncRole()
        end
      end)
    end
    dodgeSyncRole()
  end

  local function autoDodgeStart()
    if not autoDodge.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    if dodgeWatch then
      if dodgeWatch.ready then dodgeSyncRole() end
      return
    end
    local watch = {}
    dodgeWatch = watch
    buildDynamicCatalog()
    if dodgeWatch ~= watch or not autoDodge.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    watch.ready = true
    dodgeRoleConn = localPlayer:GetPropertyChangedSignal("Character"):Connect(function()
      if dodgeWatch == watch then dodgeBindMyChar(localPlayer.Character) end
    end)
    dodgeBindMyChar(localPlayer.Character)
  end

  local function autoDodgeStop()
    dodgeBootPending = false
    dodgeWatch = nil
    dodgeStopScan()
    if dodgeCharConn then pcall(function() dodgeCharConn:Disconnect() end) dodgeCharConn = nil end
    if dodgeRoleConn then pcall(function() dodgeRoleConn:Disconnect() end) dodgeRoleConn = nil end
    for key, c in pairs(autoDodge.conns) do
      pcall(function() c:Disconnect() end)
      autoDodge.conns[key] = nil
    end
    autoDodge.bannerSeq = (autoDodge.bannerSeq or 0) + 1
    pcall(function()
      if autoDodge.gui then autoDodge.gui:Destroy() autoDodge.gui = nil end
    end)
  end

  rawset(_G, "CS_DODGE", {
    on = function() return autoDodge.on end,
    hits = function() return autoDodge.hits end,
    melee = function() return autoDodge.meleeRadius end,
    chance = function() return autoDodge.chanceRadius end,
    facing = function() return autoDodge.facingCheck end,
    notif = function() return autoDodge.showNotif end,
    cd = function() return autoDodge.debounce end,
    set = function(v)
      autoDodge.on = v and true or false
      v2.set("a750DodgeOn", autoDodge.on)
      if autoDodge.on then autoDodgeStart() else autoDodgeStop() end
      return autoDodge.on
    end,
    setMelee = function(n)
      autoDodge.meleeRadius = math.clamp(tonumber(n) or autoDodge.meleeRadius, 8, 30)
      v2.set("a750DodgeMelee", autoDodge.meleeRadius)
      return autoDodge.meleeRadius
    end,
    setChance = function(n)
      autoDodge.chanceRadius = math.clamp(tonumber(n) or autoDodge.chanceRadius, 30, 100)
      v2.set("a750DodgeChance", autoDodge.chanceRadius)
      return autoDodge.chanceRadius
    end,
    setFacing = function(v)
      autoDodge.facingCheck = v and true or false
      v2.set("a750DodgeFacing", autoDodge.facingCheck)
      return autoDodge.facingCheck
    end,
    setNotif = function(v)
      autoDodge.showNotif = v and true or false
      v2.set("a750DodgeNotif", autoDodge.showNotif)
      return autoDodge.showNotif
    end,
    setCd = function(n)
      autoDodge.debounce = math.clamp(tonumber(n) or autoDodge.debounce, 0.5, 3.0)
      v2.set("a750DodgeCd", autoDodge.debounce)
      return autoDodge.debounce
    end,
    stop = function() autoDodgeStop() end,
    trigger = function(char, skill)
      local pl = workspace:FindFirstChild("Players")
      local sv = pl and pl:FindFirstChild("Survivors")
      local m = sv and sv:FindFirstChild(char or "Guest1337")
      tryAutoDodge({ char = char or "Guest1337", skill = skill or "Punch" }, m)
    end,
    catalog = function()
      local aN, sN = 0, 0
      for _ in pairs(STUN_ANIMS) do aN += 1 end
      for _ in pairs(STUN_SOUNDS) do sN += 1 end
      return { anims = aN, sounds = sN }
    end,
    status = function()
      local aN, sN = 0, 0
      for _ in pairs(STUN_ANIMS) do aN += 1 end
      for _ in pairs(STUN_SOUNDS) do sN += 1 end
      return string.format("on=%s hits=%d melee=%.0f chance=%.0f facing=%s notif=%s cd=%.1f anims=%d snds=%d",
        tostring(autoDodge.on), autoDodge.hits, autoDodge.meleeRadius, autoDodge.chanceRadius,
        tostring(autoDodge.facingCheck), tostring(autoDodge.showNotif), autoDodge.debounce, aN, sN)
    end,
  })

  -- Section UI Controls in killerTab
  local dodgeSec = dodgeM1Sec.dodge
  CFG_UI["AutoDodgeOn"] = dodgeSec:AddToggle("AutoDodgeOn", {
    Text = "Auto Dodge",
    Default = autoDodge.on,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_DODGE.set(v) end)
    end,
  })
  CFG_UI["AutoDodgeMelee"] = dodgeSec:AddSlider("AutoDodgeMelee", {
    Text = "Melee Radius (studs)",
    Min = 8,
    Max = 30,
    Default = autoDodge.meleeRadius,
    Rounding = 0,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_DODGE.setMelee(n) end)
    end,
  })
  CFG_UI["AutoDodgeChance"] = dodgeSec:AddSlider("AutoDodgeChance", {
    Text = "Chance Gun Radius (studs)",
    Min = 30,
    Max = 100,
    Default = autoDodge.chanceRadius,
    Rounding = 0,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_DODGE.setChance(n) end)
    end,
  })
  CFG_UI["AutoDodgeFacing"] = dodgeSec:AddToggle("AutoDodgeFacing", {
    Text = "Facing Check",
    Default = autoDodge.facingCheck,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_DODGE.setFacing(v) end)
    end,
  })
  CFG_UI["AutoDodgeNotif"] = dodgeSec:AddToggle("AutoDodgeNotif", {
    Text = "Screen Notification",
    Default = autoDodge.showNotif,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_DODGE.setNotif(v) end)
    end,
  })
  CFG_UI["AutoDodgeCd"] = dodgeSec:AddSlider("AutoDodgeCd", {
    Text = "Debounce Cooldown (s)",
    Min = 0.5,
    Max = 3.0,
    Default = autoDodge.debounce,
    Rounding = 1,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_DODGE.setCd(n) end)
    end,
  })

  if autoDodge.on then
    task.defer(function()
      if dodgeBootPending then autoDodgeStart() end
    end)
  end
end

-- [A751] Noli Suite (Event-Driven Direct Config Control 1.0-16.0 | Independent Custom Speed | On-Demand Wall-Safe Aimbot | Anti-Crash | 30Hz Auto Detonate Nova)
do

  local noli = {
    rushCtrl = v2.get("a751NoliRushCtrl", false) and true or false,
    turnStrength = math.clamp(tonumber(v2.get("a751NoliTurnStr", 5.0)) or 5.0, 1.0, 16.0),
    rushAim = v2.get("a751NoliRushAim", false) and true or false,
    speedOn = v2.get("a751NoliSpdOn", false) and true or false,
    dashSpeed = math.clamp(tonumber(v2.get("a751NoliDashSpd", 60)) or 60, 45, 110),
    antiCrash = v2.get("a751NoliAntiCrash", false) and true or false,
    autoNova = v2.get("a751NoliAutoNova", false) and true or false,
    novaRadius = math.clamp(tonumber(v2.get("a751NoliNovaRad", 12)) or 12, 6, 24),
    aimBound = false,
    aimSteppedConn = nil,
    savedAutoRotate = nil,
    curDir = nil,
    activeSteerDir = nil,
    dashStartAt = 0,
    sawDashMult = false,
    waypoints = {},
    wpIdx = 1,
    lastPathTargetPos = nil,
    lastPathAt = 0,
    pathBusy = false,
    actorsMod = nil,
    savedConfigs = setmetatable({}, { __mode = "k" }),
    canonicalOrig = {},
    charConns = {},
    charAddedConn = nil,
    netMod = nil,
    origFireServerConn = nil,
    hookedNet = false,
    wallBlockedInDash = false,
    wallHugNormal = nil,
    wallHugTangent = nil,
    wallHugAt = 0,
    allowHeadOnCrash = false,
    headOnCrashUntil = 0,
    novaConn = nil,
    novaAcc = 0,
    projMod = nil,
    detonatedIds = {},
    lastNovaFireAt = 0,
  }

  local losRayParams = RaycastParams.new()
  losRayParams.FilterType = Enum.RaycastFilterType.Exclude
  losRayParams.IgnoreWater = true
  losRayParams.RespectCanCollide = true

  local STEER_ANGLES = {
    { math.cos(math.rad(20)), math.sin(math.rad(20)) },
    { math.cos(math.rad(-20)), math.sin(math.rad(-20)) },
    { math.cos(math.rad(40)), math.sin(math.rad(40)) },
    { math.cos(math.rad(-40)), math.sin(math.rad(-40)) },
    { math.cos(math.rad(65)), math.sin(math.rad(65)) },
    { math.cos(math.rad(-65)), math.sin(math.rad(-65)) },
    { math.cos(math.rad(90)), math.sin(math.rad(90)) },
    { math.cos(math.rad(-90)), math.sin(math.rad(-90)) },
  }

  -- 1. Direct O(1) Config Patcher (Zero Per-Frame Polling | Non-Linear Smooth Curve & Inverse Burst Compensation)
  -- Game formula: TurnRate = VoidRushTurnSpeed * (VoidRushInitialTurnMult * ease + 1).
  local function patchSingleConfig(cfg, canonicalKey, isClone)
    if type(cfg) ~= "table" then return end
    if cfg.VoidRushTurnSpeed == nil and cfg.VoidRushDashSpeed == nil then return end
    local orig = noli.savedConfigs[cfg]
    if not orig then
      local baseCanon = noli.canonicalOrig["__BASE__"]
      local skinCanon = canonicalKey and noli.canonicalOrig[canonicalKey]
      if isClone then
        local ref = skinCanon or baseCanon
        orig = {
          turn = (ref and ref.turn) or cfg.VoidRushTurnSpeed or 1,
          mult = (ref and ref.mult) or cfg.VoidRushInitialTurnMult or 6.6,
          dur  = (ref and ref.dur)  or cfg.VoidRushInitialTurnDuration or 1.5,
          spd  = (ref and ref.spd)  or cfg.VoidRushDashSpeed or 60,
        }
      else
        orig = {
          turn = (skinCanon and skinCanon.turn) or cfg.VoidRushTurnSpeed or (baseCanon and baseCanon.turn) or 1,
          mult = (skinCanon and skinCanon.mult) or cfg.VoidRushInitialTurnMult or (baseCanon and baseCanon.mult) or 6.6,
          dur  = (skinCanon and skinCanon.dur)  or cfg.VoidRushInitialTurnDuration or (baseCanon and baseCanon.dur) or 1.5,
          spd  = (skinCanon and skinCanon.spd)  or cfg.VoidRushDashSpeed or (baseCanon and baseCanon.spd) or 60,
        }
        if canonicalKey and not noli.canonicalOrig[canonicalKey] then
          noli.canonicalOrig[canonicalKey] = orig
        end
      end
      noli.savedConfigs[cfg] = orig
    end
    local alive = __PLUS_GEN_ALIVE and not _G.__CS_KILLED
    if alive and (noli.rushCtrl or noli.rushAim) then
      local ratio = math.clamp((noli.turnStrength - 1.0) / 15.0, 0.0, 1.0)
      local curved = ratio ^ 1.35
      local baseTurn = (orig.turn > 1e-4) and orig.turn or 0.15
      local sustainedMult = 1.0 + curved * 6.5
      local newTurn = baseTurn * sustainedMult
      if noli.rushAim then
        newTurn = math.max(newTurn, 1.5 + curved * 6.0)
      end
      local origPeak = baseTurn * ((orig.mult or 6.6) + 1.0)
      local targetPeak = math.max(newTurn, origPeak * (1.0 + curved * 0.25))
      cfg.VoidRushTurnSpeed = newTurn
      cfg.VoidRushInitialTurnMult = math.max(0.0, (targetPeak / math.max(newTurn, 1e-4)) - 1.0)
      cfg.VoidRushInitialTurnDuration = orig.dur
    else
      cfg.VoidRushTurnSpeed = orig.turn
      cfg.VoidRushInitialTurnMult = orig.mult
      cfg.VoidRushInitialTurnDuration = orig.dur
    end

    noli.origDashSpeed = orig.spd
    if alive and noli.speedOn then
      cfg.VoidRushDashSpeed = noli.dashSpeed
    else
      cfg.VoidRushDashSpeed = orig.spd
    end
  end

  local function syncNoliConfigs()
    pcall(function()
      local assets = replicatedStorage:FindFirstChild("Assets")
      local killers = assets and assets:FindFirstChild("Killers")
      local noliFolder = killers and killers:FindFirstChild("Noli")
      local baseCfgMod = noliFolder and noliFolder:FindFirstChild("Config")
      if baseCfgMod and baseCfgMod:IsA("ModuleScript") then
        local ok, baseCfg = pcall(require, baseCfgMod)
        if ok and type(baseCfg) == "table" then patchSingleConfig(baseCfg, "__BASE__", false) end
      end

      local chNow = localPlayer.Character
      local mySkinKey = nil
      if chNow then
        local skAttr = chNow:GetAttribute("SkinName")
        if type(skAttr) == "string" and skAttr ~= "" then
          local skins = assets and assets:FindFirstChild("Skins")
          local skinKillers = skins and skins:FindFirstChild("Killers")
          local noliSkins = skinKillers and skinKillers:FindFirstChild("Noli")
          local skFolder = noliSkins and noliSkins:FindFirstChild(skAttr)
          local sCfgMod = skFolder and skFolder:FindFirstChild("Config")
          if sCfgMod and sCfgMod:IsA("ModuleScript") then
            local okS, sCfg = pcall(require, sCfgMod)
            if okS and type(sCfg) == "table" then
              mySkinKey = "skin:" .. skAttr
              patchSingleConfig(sCfg, mySkinKey, false)
            end
          end
        end
      end

      if not noli.actorsMod then
        local okA, aMod = pcall(function()
          return require(replicatedStorage.Modules.Gameplay.Actors)
        end)
        if okA and type(aMod) == "table" then noli.actorsMod = aMod end
      end
      local curActors = noli.actorsMod and noli.actorsMod.CurrentActors
      if type(curActors) == "table" then
        local myActor = curActors[localPlayer]
        if type(myActor) == "table" and type(myActor.Config) == "table" then
          patchSingleConfig(myActor.Config, mySkinKey or "__BASE__", true)
        end
        for _, act in pairs(curActors) do
          if type(act) == "table" and (act.Player == localPlayer or act.Rig == localPlayer.Character) and type(act.Config) == "table" then
            patchSingleConfig(act.Config, mySkinKey or "__BASE__", true)
          end
        end
      end

      for cfg in pairs(noli.savedConfigs) do
        patchSingleConfig(cfg)
      end

      -- If currently mid-dash when Custom Speed toggle/slider changes, update active SpeedMultiplier once
      local ch = localPlayer.Character
      if ch and (ch.Name == "Noli" or ch:GetAttribute("CharacterName") == "Noli") then
        local sm = ch:FindFirstChild("SpeedMultipliers")
        local dashMult = sm and sm:FindFirstChild("VoidRushDash")
        if dashMult and dashMult:IsA("NumberValue") then
          local targetSpd = (noli.speedOn and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) and noli.dashSpeed or (noli.origDashSpeed or 60)
          dashMult.Value = targetSpd / 8
        end
      end
    end)
  end

  local function resetPathState()
    noli.waypoints = {}
    noli.wpIdx = 1
    noli.lastPathTargetPos = nil
    noli.lastPathAt = 0
  end

  local function isNoliChar(ch)
    return ch ~= nil and ch.Parent ~= nil and (ch.Name == "Noli" or ch:GetAttribute("CharacterName") == "Noli")
  end

  local function isNoliDashing(ch)
    if not isNoliChar(ch) then return false end
    if ch:GetAttribute("VoidRushState") == "Dashing" then return true end
    local sm = ch:FindFirstChild("SpeedMultipliers")
    if sm and sm:FindFirstChild("VoidRushDash") ~= nil then return true end
    return false
  end

  local function releaseAimRotLock()
    if noli.savedAutoRotate ~= nil or a724RotLocks["noli_aim"] then
      noli.savedAutoRotate = nil
      pcall(function()
        local ch = localPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        a724RotUnlock(hum, "noli_aim")
        if hum and not isNoliDashing(ch) then
          hum:Move(Vector3.zero)
        end
      end)
    end
  end

  local function unbindAimStep()
    local wasBound = noli.aimBound
    if noli.aimBound then
      noli.aimBound = false
      pcall(function() runService:UnbindFromRenderStep("CSNoliRushAim") end)
    end
    if noli.aimSteppedConn then
      local sc = noli.aimSteppedConn
      noli.aimSteppedConn = nil
      pcall(function() sc:Disconnect() end)
    end
    if wasBound or noli.savedAutoRotate ~= nil or a724RotLocks["noli_aim"] then
      releaseAimRotLock()
    end
    noli.curDir = nil
    noli.activeSteerDir = nil
    noli.sawDashMult = false
    noli.dashStartAt = 0
    resetPathState()
  end

  local losFilter = {}
  local lastLosMy, lastLosTarget, lastLosCam, lastLosPf = nil, nil, nil, nil
  local function refreshLosFilter(myChar, targetChar)
    local cam = workspaceService.CurrentCamera
    local pf = workspaceService:FindFirstChild("Players")
    if myChar ~= lastLosMy or targetChar ~= lastLosTarget or cam ~= lastLosCam or pf ~= lastLosPf then
      lastLosMy, lastLosTarget, lastLosCam, lastLosPf = myChar, targetChar, cam, pf
      table.clear(losFilter)
      if pf then losFilter[#losFilter + 1] = pf end
      if myChar then losFilter[#losFilter + 1] = myChar end
      if targetChar then losFilter[#losFilter + 1] = targetChar end
      if cam then losFilter[#losFilter + 1] = cam end
      if visFolder then losFilter[#losFilter + 1] = visFolder end
      if a742pFolder then losFilter[#losFilter + 1] = a742pFolder end
      losRayParams.FilterDescendantsInstances = losFilter
    end
  end

  local function hasLineOfSight(fromPos, myChar, targetChar, toPos)
    local origin = fromPos + Vector3.new(0, 0.6, 0)
    local dest = toPos + Vector3.new(0, 0.6, 0)
    local delta = dest - origin
    if delta.Magnitude < 0.5 then return true end
    refreshLosFilter(myChar, targetChar)
    local hit = workspaceService:Raycast(origin, delta, losRayParams)
    return hit == nil
  end

  local function isCorridorClear(origin, dir, dist)
    if workspaceService:Raycast(origin, dir * dist, losRayParams) ~= nil then
      return false
    end
    local sideDist = math.min(dist, 4.5)
    local rightVec = Vector3.new(-dir.Z * 1.2, 0, dir.X * 1.2)
    if workspaceService:Raycast(origin + rightVec, dir * sideDist, losRayParams) ~= nil then
      return false
    end
    if workspaceService:Raycast(origin - rightVec, dir * sideDist, losRayParams) ~= nil then
      return false
    end
    return true
  end

  local function findOpenSteerDir(fromPos, myChar, targetChar, desiredDir, maxDist)
    if not desiredDir then return nil end
    refreshLosFilter(myChar, targetChar)
    local origin = fromPos + Vector3.new(0, 0.6, 0)
    local checkDist = math.clamp(maxDist or 8.0, 2.5, 9.5)
    if isCorridorClear(origin, desiredDir, checkDist) then
      return desiredDir
    end
    local dx, dz = desiredDir.X, desiredDir.Z
    for i = 1, #STEER_ANGLES do
      local cs, sn = STEER_ANGLES[i][1], STEER_ANGLES[i][2]
      local cand = Vector3.new(dx * cs - dz * sn, 0, dx * sn + dz * cs)
      if isCorridorClear(origin, cand, checkDist) then
        return cand
      end
    end
    if workspaceService:Raycast(origin, desiredDir * 3.8, losRayParams) == nil then
      return desiredDir
    end
    for i = 1, #STEER_ANGLES do
      local cs, sn = STEER_ANGLES[i][1], STEER_ANGLES[i][2]
      local cand = Vector3.new(dx * cs - dz * sn, 0, dx * sn + dz * cs)
      if workspaceService:Raycast(origin, cand * 4.2, losRayParams) == nil then
        return cand
      end
    end
    return nil
  end

  noli.findNearestSurvivor = function(myPos, myLookFlat, myChar)
    local pf = workspaceService:FindFirstChild("Players")
    local sf = pf and pf:FindFirstChild("Survivors")
    if not sf then return nil, nil, false end
    local bestVisChar, bestVisHrp, bestVisScore = nil, nil, math.huge
    local bestOccChar, bestOccHrp, bestOccD = nil, nil, 55
    for _, ch in ipairs(sf:GetChildren()) do
      if ch:IsA("Model") and ch ~= localPlayer.Character and not ch:GetAttribute("Undetectable") then
        local hrp = ch:FindFirstChild("HumanoidRootPart")
        local hum = ch:FindFirstChildOfClass("Humanoid")
        if hrp and hum and hum.Health > 0 then
          local tPos = hrp.Position
          local d = (tPos - myPos).Magnitude
          if d <= 150 then
            if hasLineOfSight(myPos, myChar, ch, tPos) then
              local score = d
              if myLookFlat and d > 0.5 then
                local flatTo = Vector3.new(tPos.X - myPos.X, 0, tPos.Z - myPos.Z)
                if flatTo.Magnitude > 0.1 then
                  local dot = myLookFlat:Dot(flatTo.Unit)
                  score = d * (1.0 - 0.22 * dot)
                end
              end
              if score < bestVisScore then
                bestVisScore = score
                bestVisChar = ch
                bestVisHrp = hrp
              end
            elseif d < bestOccD then
              bestOccD = d
              bestOccChar = ch
              bestOccHrp = hrp
            end
          end
        end
      end
    end
    if bestVisChar then
      return bestVisChar, bestVisHrp, true
    end
    return bestOccChar, bestOccHrp, false
  end

  noli.computePathThrottled = function(fromPos, toPos)
    if noli.pathBusy then return end
    local now = os.clock()
    local movedFar = (not noli.lastPathTargetPos)
      or (Vector2.new(toPos.X - noli.lastPathTargetPos.X, toPos.Z - noli.lastPathTargetPos.Z).Magnitude > 6)
    if not movedFar and (now - noli.lastPathAt) < 0.30 then return end
    noli.pathBusy = true
    task.spawn(function()
      local ok = pcall(function()
        local path = game:GetService("PathfindingService"):CreatePath({
          AgentRadius = 2.2,
          AgentHeight = 5,
          AgentCanJump = false,
          WaypointSpacing = 3,
        })
        path:ComputeAsync(fromPos, toPos)
        if path.Status == Enum.PathStatus.Success then
          local wps = path:GetWaypoints()
          if #wps > 0 then
            local startIdx = 1
            for i = 1, #wps do
              local wp = wps[i].Position
              if Vector2.new(wp.X - fromPos.X, wp.Z - fromPos.Z).Magnitude > 3.5 then
                startIdx = i
                break
              end
            end
            noli.waypoints = wps
            noli.wpIdx = math.min(startIdx, #wps)
            noli.lastPathTargetPos = wps[#wps].Position
          else
            resetPathState()
          end
        else
          resetPathState()
        end
      end)
      if not ok then resetPathState() end
      noli.lastPathAt = os.clock()
      noli.pathBusy = false
    end)
  end

  local function flatUnit(fromPos, toPos)
    local v = Vector3.new(toPos.X - fromPos.X, 0, toPos.Z - fromPos.Z)
    if v.Magnitude < 0.25 then return nil end
    return v.Unit
  end

  noli.computeHybridSteer = function(myHrp, myChar, targetChar, targetHrp, hasLos, allowLead)
    local myPos = myHrp.Position
    local rawTargetPos = targetHrp.Position
    local distToTarget = (rawTargetPos - myPos).Magnitude

    if hasLos then
      resetPathState()
      local aimPos = rawTargetPos
      if allowLead then
        local vel = targetHrp.AssemblyLinearVelocity
        local flatV = Vector3.new(vel.X, 0, vel.Z)
        if flatV.Magnitude > 1.5 and flatV.Magnitude < 90 then
          local leadT = math.clamp(distToTarget / 65, 0.02, 0.22)
          local candPos = rawTargetPos + flatV * leadT
          if hasLineOfSight(myPos, myChar, targetChar, candPos) then
            aimPos = candPos
          end
        end
      end
      local direct = flatUnit(myPos, aimPos)
      return findOpenSteerDir(myPos, myChar, targetChar, direct, math.min(distToTarget, 8.5)) or direct
    end

    noli.computePathThrottled(myPos, rawTargetPos)
    local wps = noli.waypoints
    if not wps or #wps == 0 then
      return findOpenSteerDir(myPos, myChar, targetChar, flatUnit(myPos, rawTargetPos), 8.0)
    end

    while noli.wpIdx < #wps do
      local wp = wps[noli.wpIdx].Position
      if Vector2.new(wp.X - myPos.X, wp.Z - myPos.Z).Magnitude < 4.2 then
        noli.wpIdx += 1
      else
        break
      end
    end

    local chosenPos = nil
    local accDist = 0
    local prevPos = myPos
    for i = noli.wpIdx, #wps do
      local wpPos = wps[i].Position
      local seg = Vector2.new(wpPos.X - prevPos.X, wpPos.Z - prevPos.Z).Magnitude
      accDist += seg
      prevPos = wpPos
      if accDist <= 11.5 and hasLineOfSight(myPos, myChar, targetChar, wpPos) then
        chosenPos = wpPos
      else
        break
      end
    end

    if not chosenPos then
      return findOpenSteerDir(myPos, myChar, targetChar, flatUnit(myPos, rawTargetPos), 8.0)
    end

    local wpDir = flatUnit(myPos, chosenPos)
    return findOpenSteerDir(myPos, myChar, targetChar, wpDir, 7.5)
  end

  noli.turnRateClamp = function(curDir, targetDir, dt, maxRadPerSec)
    if not targetDir then return curDir end
    local tx, tz = targetDir.X, targetDir.Z
    local tMag = math.sqrt(tx * tx + tz * tz)
    if tMag < 0.001 then return curDir end
    tx, tz = tx / tMag, tz / tMag
    if not curDir or curDir.Magnitude < 0.001 then
      return Vector3.new(tx, 0, tz)
    end
    local cx, cz = curDir.X, curDir.Z
    local cMag = math.sqrt(cx * cx + cz * cz)
    if cMag < 0.001 then
      return Vector3.new(tx, 0, tz)
    end
    cx, cz = cx / cMag, cz / cMag
    local dot = math.clamp(cx * tx + cz * tz, -1, 1)
    local angle = math.acos(dot)
    local dtClamped = math.clamp(dt or 0.016, 0.002, 0.05)
    local maxTurn = math.min((maxRadPerSec or 4.5) * dtClamped, 0.85)
    if angle <= maxTurn then
      return Vector3.new(tx, 0, tz)
    end
    local sign = (cz * tx - cx * tz < -1e-5) and -1 or 1
    local stepAng = maxTurn * sign
    local cs, sn = math.cos(stepAng), math.sin(stepAng)
    return Vector3.new(cx * cs + cz * sn, 0, -cx * sn + cz * cs)
  end

  local function applyDashSteerFrame(myHrp, hum, steerDir, syncCam)
    if not (myHrp and myHrp.Parent and hum and hum.Parent and steerDir) then return end
    if noli.savedAutoRotate == nil then
      noli.savedAutoRotate = hum.AutoRotate
    end
    a724RotLock(hum, "noli_aim")
    hum.AutoRotate = false
    pcall(function() myHrp.AssemblyAngularVelocity = Vector3.zero end)
    myHrp.CFrame = CFrame.lookAt(myHrp.Position, myHrp.Position + steerDir)
    local curVel = myHrp.AssemblyLinearVelocity
    local flatSpd = math.sqrt(curVel.X * curVel.X + curVel.Z * curVel.Z)
    if flatSpd > 8 then
      myHrp.AssemblyLinearVelocity = Vector3.new(steerDir.X * flatSpd, curVel.Y, steerDir.Z * flatSpd)
    end
    hum:Move(steerDir)
    if syncCam then
      local cam = workspaceService.CurrentCamera
      if cam then
        local camLv = cam.CFrame.LookVector
        local oldFlat = Vector3.new(camLv.X, 0, camLv.Z)
        if oldFlat.Magnitude > 0.001 then
          local focusPos = cam.Focus.Position
          local oldYawCF = CFrame.lookAt(focusPos, focusPos + oldFlat.Unit)
          local newYawCF = CFrame.lookAt(focusPos, focusPos + steerDir)
          cam.CFrame = newYawCF * oldYawCF:ToObjectSpace(cam.CFrame)
        end
      end
    end
  end

  -- 2. On-Demand Aimbot RenderStep (Runs ONLY during Void Rush Dash at RenderPriority.Last)
  noli.noliAimStep = function(dt)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not noli.rushAim then
      unbindAimStep()
      return
    end
    local ch = localPlayer.Character
    if not isNoliDashing(ch) then
      unbindAimStep()
      return
    end
    if (os.clock() - (noli.dashStartAt or 0)) > 6.5 then
      unbindAimStep()
      return
    end

    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if not (myHrp and hum and hum.Health > 0) then
      unbindAimStep()
      return
    end

    local lv = myHrp.CFrame.LookVector
    local actualDir = Vector3.new(lv.X, 0, lv.Z)
    actualDir = (actualDir.Magnitude > 0.01) and actualDir.Unit or (noli.curDir or Vector3.new(0, 0, -1))
    local refDir = (noli.curDir and noli.curDir.Magnitude > 0.01) and noli.curDir.Unit or actualDir

    local tChar, tHrp, hasLos = noli.findNearestSurvivor(myHrp.Position, refDir, ch)
    if not (tChar and tHrp) then
      noli.activeSteerDir = nil
      noli.curDir = actualDir
      releaseAimRotLock()
      return
    end

    local desiredDir = noli.computeHybridSteer(myHrp, ch, tChar, tHrp, hasLos, noli.turnStrength >= 4.0)
    if not desiredDir then
      noli.activeSteerDir = nil
      noli.curDir = actualDir
      releaseAimRotLock()
      return
    end

    local ratio = math.clamp((noli.turnStrength - 1.0) / 15.0, 0.0, 1.0)
    local maxRadPerSec = 2.2 + (ratio ^ 1.2) * 12.0
    local dtClamped = math.clamp(dt or 0.016, 0.002, 0.05)

    local steerDir = noli.turnRateClamp(refDir, desiredDir, dtClamped, maxRadPerSec)
    noli.curDir = steerDir
    noli.activeSteerDir = steerDir
    applyDashSteerFrame(myHrp, hum, steerDir, true)
  end

  local function bindAimStepIfDashing()
    local ch = localPlayer.Character
    if not isNoliChar(ch) then
      unbindAimStep()
      return
    end
    syncNoliConfigs()
    if noli.rushAim and isNoliDashing(ch) then
      if not noli.aimBound then
        noli.aimBound = true
        noli.dashStartAt = os.clock()
        noli.activeSteerDir = nil
        local sm = ch:FindFirstChild("SpeedMultipliers")
        noli.sawDashMult = (sm and sm:FindFirstChild("VoidRushDash") ~= nil) or false
        local myHrp = ch:FindFirstChild("HumanoidRootPart")
        if myHrp then
          local lv0 = myHrp.CFrame.LookVector
          noli.curDir = Vector3.new(lv0.X, 0, lv0.Z).Magnitude > 0.01 and Vector3.new(lv0.X, 0, lv0.Z).Unit or Vector3.new(0, 0, -1)
        end
        pcall(function()
          runService:UnbindFromRenderStep("CSNoliRushAim")
          runService:BindToRenderStep("CSNoliRushAim", Enum.RenderPriority.Last.Value, noli.noliAimStep)
        end)
        if not noli.aimSteppedConn then
          noli.aimSteppedConn = runService.Stepped:Connect(function()
            if not noli.aimBound or not noli.rushAim or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
            local cNow = localPlayer.Character
            if not isNoliDashing(cNow) or not noli.activeSteerDir then return end
            local hrpNow = cNow:FindFirstChild("HumanoidRootPart")
            local humNow = cNow:FindFirstChildOfClass("Humanoid")
            if hrpNow and humNow and humNow.Health > 0 then
              applyDashSteerFrame(hrpNow, humNow, noli.activeSteerDir, false)
            end
          end)
        end
      end
    else
      unbindAimStep()
    end
  end

  local noliCharSeq = 0
  local noliSmThread = nil

  local function clearCharConns()
    noliCharSeq += 1
    if noliSmThread then
      local th = noliSmThread
      noliSmThread = nil
      if coroutine.running() ~= th then
        pcall(task.cancel, th)
      end
    end
    for i = #noli.charConns, 1, -1 do
      local c = noli.charConns[i]
      noli.charConns[i] = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local function getMyNoliActor()
    if not noli.actorsMod then
      local okA, aMod = pcall(function()
        return require(replicatedStorage.Modules.Gameplay.Actors)
      end)
      if okA and type(aMod) == "table" then noli.actorsMod = aMod end
    end
    local curActors = noli.actorsMod and noli.actorsMod.CurrentActors
    if type(curActors) ~= "table" then return nil end
    local act = curActors[localPlayer]
    if type(act) == "table" then return act end
    for _, a in pairs(curActors) do
      if type(a) == "table" and (a.Player == localPlayer or a.Rig == localPlayer.Character) then
        return a
      end
    end
    return nil
  end

  noli.isHoldingVoidRush = function()
    local act = getMyNoliActor()
    local held = act and act.HeldAbilities
    if type(held) == "table" then
      return held.VoidRush == true or (held.VoidRush ~= nil and held.VoidRush ~= false)
    end
    return false
  end

  local function unbindAntiCrashStep()
    if noli.acBound then
      noli.acBound = false
      pcall(function() runService:UnbindFromRenderStep("CSNoliAntiCrash") end)
    end
    noli.wallBlockedInDash = false
    noli.wallHugNormal = nil
    noli.wallHugTangent = nil
    noli.wallHugAt = 0
    noli.allowHeadOnCrash = false
    noli.headOnCrashUntil = 0
  end

  local function flatNormalOf(hit)
    if not hit then return nil end
    local fn = Vector3.new(hit.Normal.X, 0, hit.Normal.Z)
    if fn.Magnitude < 0.25 then return nil end
    return fn.Unit
  end

  local function probeNoliHitboxWall(myHrp, ch)
    local now = os.clock()
    local pos = myHrp.Position
    local hrpLv = myHrp.CFrame.LookVector
    local boxLook = Vector3.new(hrpLv.X, 0, hrpLv.Z)
    boxLook = (boxLook.Magnitude > 0.01) and boxLook.Unit or Vector3.new(0, 0, -1)
    local boxRight = Vector3.new(-boxLook.Z, 0, boxLook.X)
    local curVel = myHrp.AssemblyLinearVelocity
    local curFlatVel = Vector3.new(curVel.X, 0, curVel.Z)
    local curFlatSpd = curFlatVel.Magnitude
    local moveDir = (curFlatSpd > 2.5) and curFlatVel.Unit or boxLook
    refreshLosFilter(ch, nil)

    if now <= (noli.headOnCrashUntil or 0) then
      return true, nil, math.huge, moveDir, boxLook, curVel, curFlatSpd
    end

    local halfW = 1.65
    local reachF = 3.2
    local originC = pos
    local originFL = pos - boxRight * halfW
    local originFR = pos + boxRight * halfW
    local hitC = workspaceService:Raycast(originC, boxLook * reachF, losRayParams)
    local hitFL = workspaceService:Raycast(originFL, boxLook * reachF, losRayParams)
    local hitFR = workspaceService:Raycast(originFR, boxLook * reachF, losRayParams)
    local nC = flatNormalOf(hitC)
    local nFL = flatNormalOf(hitFL)
    local nFR = flatNormalOf(hitFR)
    local distC = nC and (hitC.Position - originC).Magnitude or nil
    local distFL = nFL and (hitFL.Position - originFL).Magnitude or nil
    local distFR = nFR and (hitFR.Position - originFR).Magnitude or nil

    local hitMove = (curFlatSpd > 4.0) and workspaceService:Raycast(pos, moveDir * 2.8, losRayParams) or nil
    local nMove = flatNormalOf(hitMove)
    local distMove = nMove and (hitMove.Position - pos).Magnitude or nil

    local recentHug = (now - (noli.wallHugAt or 0)) <= 0.25 and noli.wallHugNormal ~= nil
    local frontNorm = nC or nFL or nFR
    local sameWallAsHug = recentHug and frontNorm ~= nil and (noli.wallHugNormal:Dot(frontNorm) >= 0.72)

    local isDirectFrontFaceCrash = false
    if not sameWallAsHug then
      if nC and distC and distC <= 2.9 and boxLook:Dot(-nC) >= 0.93 and moveDir:Dot(-nC) >= 0.78 then
        isDirectFrontFaceCrash = true
      elseif nFL and nFR and distFL and distFR and distFL <= 2.8 and distFR <= 2.8 and math.abs(distFL - distFR) <= 0.55 and boxLook:Dot(-nFL) >= 0.88 then
        isDirectFrontFaceCrash = true
      elseif recentHug and nMove and distMove and distMove <= 2.4 and (noli.wallHugNormal:Dot(nMove) < 0.35) and moveDir:Dot(-nMove) >= 0.85 then
        isDirectFrontFaceCrash = true
      end
    end
    if isDirectFrontFaceCrash then
      noli.headOnCrashUntil = now + 0.28
      noli.allowHeadOnCrash = true
      return true, nil, 0, moveDir, boxLook, curVel, curFlatSpd
    end

    local dirCL = (boxLook * 0.788 - boxRight * 0.615).Unit
    local dirCR = (boxLook * 0.788 + boxRight * 0.615).Unit
    local dirSL = (boxLook * 0.259 - boxRight * 0.966).Unit
    local dirSR = (boxLook * 0.259 + boxRight * 0.966).Unit
    local hitCL = workspaceService:Raycast(pos, dirCL * 2.35, losRayParams)
    local hitCR = workspaceService:Raycast(pos, dirCR * 2.35, losRayParams)
    local hitSL = workspaceService:Raycast(pos, dirSL * 2.15, losRayParams)
    local hitSR = workspaceService:Raycast(pos, dirSR * 2.15, losRayParams)

    local bestNormal, bestDist = nil, math.huge
    local function considerHit(h, origPos, maxAllowed)
      if not h then return end
      local fn = flatNormalOf(h)
      if not fn then return end
      local d = (h.Position - origPos).Magnitude
      if d > maxAllowed then return end
      if d < bestDist then
        bestDist = d
        bestNormal = fn
      end
    end
    considerHit(hitC, originC, 2.25)
    considerHit(hitFL, originFL, 2.20)
    considerHit(hitFR, originFR, 2.20)
    considerHit(hitCL, pos, 2.20)
    considerHit(hitCR, pos, 2.20)
    considerHit(hitSL, pos, 2.05)
    considerHit(hitSR, pos, 2.05)
    return false, bestNormal, bestDist, moveDir, boxLook, curVel, curFlatSpd
  end

  noli.noliAntiCrashStep = function()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not noli.antiCrash then
      unbindAntiCrashStep()
      return
    end
    local ch = localPlayer.Character
    if not isNoliDashing(ch) then
      unbindAntiCrashStep()
      return
    end
    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    if not myHrp then return end
    if noli.isHoldingVoidRush() then
      local act = getMyNoliActor()
      local cfgSpd = (act and type(act.Config) == "table" and tonumber(act.Config.VoidRushDashSpeed))
        or (noli.speedOn and noli.dashSpeed)
        or noli.origDashSpeed
        or 60
      local minSpd = (cfgSpd / 3.5) + 3.5
      local isDirectFront, wallNormal, wallDist, moveDir, boxLook, curVel, curFlatSpd = probeNoliHitboxWall(myHrp, ch)

      if noli.rushAim and noli.activeSteerDir then
        if isDirectFront then
          noli.allowHeadOnCrash = true
          return
        end
        noli.allowHeadOnCrash = false
        local flat = noli.activeSteerDir
        if wallNormal and wallDist <= 2.25 and flat:Dot(-wallNormal) > 0.12 then
          local t1 = Vector3.new(-wallNormal.Z, 0, wallNormal.X)
          local t2 = -t1
          local t = (flat:Dot(t1) >= flat:Dot(t2)) and t1 or t2
          noli.activeSteerDir = t
          noli.curDir = t
          local slideFloor = math.max(minSpd + 4.5, cfgSpd * 0.62)
          local targetSpd = math.max(curFlatSpd, slideFloor)
          myHrp.AssemblyLinearVelocity = Vector3.new(t.X * targetSpd, curVel.Y, t.Z * targetSpd)
          return
        end
        if curVel.Magnitude <= minSpd then
          local openDir = findOpenSteerDir(myHrp.Position, ch, nil, flat, 6.5) or flat
          myHrp.AssemblyLinearVelocity = Vector3.new(openDir.X * (minSpd + 2.5), curVel.Y, openDir.Z * (minSpd + 2.5))
        end
        return
      end

      local cam = workspaceService.CurrentCamera
      local camLv = (cam and cam.CFrame.LookVector) or boxLook
      local camFlat = Vector3.new(camLv.X, 0, camLv.Z)
      camFlat = (camFlat.Magnitude > 0.01) and camFlat.Unit or boxLook

      if isDirectFront then
        noli.allowHeadOnCrash = true
        noli.wallHugNormal = nil
        noli.wallHugTangent = nil
        noli.wallHugAt = 0
        return
      end
      noli.allowHeadOnCrash = false

      local now = os.clock()
      if wallNormal and wallDist <= 2.25 then
        local t1 = Vector3.new(-wallNormal.Z, 0, wallNormal.X)
        local t2 = -t1
        local score1 = moveDir:Dot(t1) * 0.55 + camFlat:Dot(t1) * 0.45
        local score2 = moveDir:Dot(t2) * 0.55 + camFlat:Dot(t2) * 0.45
        if noli.wallHugTangent and (now - (noli.wallHugAt or 0)) <= 0.25 then
          score1 = score1 + noli.wallHugTangent:Dot(t1) * 0.40
          score2 = score2 + noli.wallHugTangent:Dot(t2) * 0.40
        end
        local t = (score1 >= score2) and t1 or t2

        if camFlat:Dot(wallNormal) > 0.14 and boxLook:Dot(wallNormal) >= -0.05 then
          noli.wallHugNormal = nil
          noli.wallHugTangent = nil
          if curFlatSpd <= minSpd + 3.0 then
            local peelDir = (t * 0.65 + boxLook * 0.35)
            peelDir = (peelDir.Magnitude > 0.01) and peelDir.Unit or boxLook
            local wantSpd = math.max(curFlatSpd, minSpd + 4.5, cfgSpd * 0.62)
            local curFlat = Vector3.new(curVel.X, 0, curVel.Z)
            local blended = curFlat:Lerp(peelDir * wantSpd, 0.35)
            myHrp.AssemblyLinearVelocity = Vector3.new(blended.X, curVel.Y, blended.Z)
          end
          return
        end

        local pressingIntoWall = (boxLook:Dot(-wallNormal) > 0.12)
          or (moveDir:Dot(-wallNormal) > 0.08)
          or (curVel.Magnitude <= minSpd + 3.5)
        if pressingIntoWall then
          noli.wallHugNormal = wallNormal
          noli.wallHugTangent = t
          noli.wallHugAt = now
          local slideFloor = math.max(minSpd + 5.0, cfgSpd * 0.64)
          if curFlatSpd < slideFloor or moveDir:Dot(t) < 0.55 then
            local targetSpd = math.max(curFlatSpd, slideFloor)
            local curFlat = Vector3.new(curVel.X, 0, curVel.Z)
            local blended = curFlat:Lerp(t * targetSpd, 0.34)
            myHrp.AssemblyLinearVelocity = Vector3.new(blended.X, curVel.Y, blended.Z)
          end
          return
        end
      end

      if noli.wallHugNormal and (now - (noli.wallHugAt or 0)) <= 0.18 then
        local inwardDir = -noli.wallHugNormal
        if boxLook:Dot(inwardDir) > 0.22 and camFlat:Dot(inwardDir) > 0.18 then
          local carryDir = (boxLook * 0.75 + camFlat * 0.25)
          carryDir = (carryDir.Magnitude > 0.01) and carryDir.Unit or boxLook
          local carrySpd = math.max(curFlatSpd, minSpd + 5.5, cfgSpd * 0.68)
          local curFlat = Vector3.new(curVel.X, 0, curVel.Z)
          local blended = curFlat:Lerp(carryDir * carrySpd, 0.28)
          myHrp.AssemblyLinearVelocity = Vector3.new(blended.X, curVel.Y, blended.Z)
          return
        end
      else
        noli.wallHugNormal = nil
        noli.wallHugTangent = nil
      end

      if curVel.Magnitude <= minSpd then
        local openDir = findOpenSteerDir(myHrp.Position, ch, nil, boxLook, 5.5) or boxLook
        local curFlat = Vector3.new(curVel.X, 0, curVel.Z)
        local blended = curFlat:Lerp(openDir * (minSpd + 3.5), 0.40)
        myHrp.AssemblyLinearVelocity = Vector3.new(blended.X, curVel.Y, blended.Z)
      end
    elseif noli.wallBlockedInDash then
      noli.wallBlockedInDash = false
      if noli.origFireServerConn and noli.netMod then
        pcall(function()
          if noli.netIsDot then
            noli.origFireServerConn(localPlayer.Name .. "VoidRushCollision", "REMOTE_EVENT", false)
          else
            noli.origFireServerConn(noli.netMod, localPlayer.Name .. "VoidRushCollision", "REMOTE_EVENT", false)
          end
        end)
      end
    end
  end

  local function bindAntiCrashStepIfDashing()
    local ch = localPlayer.Character
    if noli.antiCrash and isNoliDashing(ch) then
      if not noli.acBound then
        noli.acBound = true
        noli.wallBlockedInDash = false
        noli.wallHugNormal = nil
        noli.wallHugTangent = nil
        noli.wallHugAt = 0
        noli.allowHeadOnCrash = false
        noli.headOnCrashUntil = 0
        pcall(function()
          runService:UnbindFromRenderStep("CSNoliAntiCrash")
          runService:BindToRenderStep("CSNoliAntiCrash", Enum.RenderPriority.Character.Value + 1, noli.noliAntiCrashStep)
        end)
      end
    else
      unbindAntiCrashStep()
    end
  end

  local function isAnyNoliDashOn()
    return noli.rushCtrl or noli.rushAim or noli.speedOn or noli.antiCrash
  end

  local function hookNoliCharacter(ch)
    clearCharConns()
    unbindAimStep()
    unbindAntiCrashStep()
    if not ch or not isAnyNoliDashOn() then return end
    local mySeq = noliCharSeq
    task.defer(function()
      if noliCharSeq ~= mySeq or not isAnyNoliDashOn() or not (ch and ch.Parent and ch:IsDescendantOf(workspaceService) and localPlayer.Character == ch and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
      if not isNoliChar(ch) then
        local waitAttrConn, waitNameConn
        local function onCharIdentityChanged()
          if noliCharSeq ~= mySeq then
            if waitAttrConn then pcall(function() waitAttrConn:Disconnect() end) waitAttrConn = nil end
            if waitNameConn then pcall(function() waitNameConn:Disconnect() end) waitNameConn = nil end
            return
          end
          if isNoliChar(ch) then
            if waitAttrConn then pcall(function() waitAttrConn:Disconnect() end) waitAttrConn = nil end
            if waitNameConn then pcall(function() waitNameConn:Disconnect() end) waitNameConn = nil end
            hookNoliCharacter(ch)
          end
        end
        waitAttrConn = ch:GetAttributeChangedSignal("CharacterName"):Connect(onCharIdentityChanged)
        waitNameConn = ch:GetPropertyChangedSignal("Name"):Connect(onCharIdentityChanged)
        noli.charConns[#noli.charConns + 1] = waitAttrConn
        noli.charConns[#noli.charConns + 1] = waitNameConn
        return
      end
      if noli.rushCtrl or noli.rushAim or noli.speedOn then syncNoliConfigs() end
      noli.charConns[#noli.charConns + 1] = ch:GetAttributeChangedSignal("VoidRushState"):Connect(function()
        if noliCharSeq ~= mySeq then return end
        local st = ch:GetAttribute("VoidRushState")
        if st == "Charging" or st == "Dashing" then
          if noli.rushCtrl or noli.rushAim or noli.speedOn then syncNoliConfigs() end
        end
        bindAimStepIfDashing()
        bindAntiCrashStepIfDashing()
      end)
      noliSmThread = task.spawn(function()
        local sm = ch:FindFirstChild("SpeedMultipliers") or ch:WaitForChild("SpeedMultipliers", 5)
        if noliCharSeq ~= mySeq then return end
        noliSmThread = nil
        if not (sm and ch.Parent and ch:IsDescendantOf(workspaceService) and localPlayer.Character == ch and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
        noli.charConns[#noli.charConns + 1] = sm.ChildAdded:Connect(function(child)
          if noliCharSeq ~= mySeq then return end
          if child.Name == "VoidRushDash" then
            if noli.rushCtrl or noli.rushAim or noli.speedOn then syncNoliConfigs() end
            bindAimStepIfDashing()
            bindAntiCrashStepIfDashing()
          end
        end)
        noli.charConns[#noli.charConns + 1] = sm.ChildRemoved:Connect(function(child)
          if noliCharSeq ~= mySeq then return end
          if child.Name == "VoidRushDash" then
            bindAimStepIfDashing()
            bindAntiCrashStepIfDashing()
          end
        end)
      end)
      bindAimStepIfDashing()
      bindAntiCrashStepIfDashing()
    end)
  end

  local function syncNoliCharHook()
    if isAnyNoliDashOn() then
      if #noli.charConns == 0 and localPlayer.Character then
        hookNoliCharacter(localPlayer.Character)
      end
    else
      clearCharConns()
    end
  end

  if localPlayer.Character then hookNoliCharacter(localPlayer.Character) end
  noli.charAddedConn = localPlayer.CharacterAdded:Connect(function(ch)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    clearCharConns()
    unbindAimStep()
    unbindAntiCrashStep()
    task.delay(0.6, function()
      if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and localPlayer.Character == ch then
        hookNoliCharacter(ch)
      end
    end)
  end)

  local function setAntiCrash(v)
    noli.antiCrash = v and true or false
    v2.set("a751NoliAntiCrash", noli.antiCrash)
    if noli.antiCrash then
      if not noli.hookedNet then
        pcall(function()
          local net = noli.netMod or require(replicatedStorage.Modules.Network.Network)
          if type(net) == "table" and type(net.FireServerConnection) == "function" then
            noli.netMod = net
            noli.origFireServerConn = net.FireServerConnection
            net.FireServerConnection = function(selfArg, eventName, kind, ...)
              if noli.antiCrash and __PLUS_GEN_ALIVE and not _G.__CS_KILLED then
                local isDot = (type(selfArg) == "string")
                noli.netIsDot = isDot
                local ev = isDot and selfArg or eventName
                local kd = isDot and eventName or kind
                if ev == (localPlayer.Name .. "VoidRushCollision") and kd == "REMOTE_EVENT" then
                  local held = isDot and kind or select(1, ...)
                  if v2.get("a720Telemetry", false) then
                    Host.mute(string.format("[CS] VoidRushCollision held=%s", tostring(held)))
                  end
                  if held then
                    local allowCrash = noli.allowHeadOnCrash or (os.clock() <= (noli.headOnCrashUntil or 0))
                    if not allowCrash and not (noli.rushAim and noli.activeSteerDir) then
                      local chNow = localPlayer.Character
                      local hrpNow = chNow and chNow:FindFirstChild("HumanoidRootPart")
                      if hrpNow then
                        local directFront = probeNoliHitboxWall(hrpNow, chNow)
                        if directFront then allowCrash = true end
                      end
                    end
                    if allowCrash then
                      noli.wallBlockedInDash = false
                      return noli.origFireServerConn(selfArg, eventName, kind, ...)
                    end
                    noli.wallBlockedInDash = true
                    return nil
                  end
                end
              end
              return noli.origFireServerConn(selfArg, eventName, kind, ...)
            end
            noli.hookedNet = true
          end
        end)
      end
      syncNoliCharHook()
      bindAntiCrashStepIfDashing()
    else
      unbindAntiCrashStep()
      if noli.hookedNet and noli.netMod and noli.origFireServerConn then
        pcall(function()
          noli.netMod.FireServerConnection = noli.origFireServerConn
        end)
        noli.hookedNet = false
      end
      syncNoliCharHook()
    end
  end

  local function setAutoNova(v)
    noli.autoNova = v and true or false
    v2.set("a751NoliAutoNova", noli.autoNova)
    if noli.novaConn then
      pcall(function() noli.novaConn:Disconnect() end)
      noli.novaConn = nil
    end
    table.clear(noli.detonatedIds)
    noli.prevNovaDist = {}
    if not noli.autoNova then return end

    pcall(function()
      if not noli.projMod then
        noli.projMod = require(replicatedStorage.Systems.Player.Game.ProjectileReplication)
      end
    end)

    noli.novaAcc = 0
    noli.novaConn = runService.Heartbeat:Connect(function(dt)
      if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not noli.autoNova then
        if noli.novaConn then noli.novaConn:Disconnect() noli.novaConn = nil end
        return
      end
      noli.novaAcc += (dt or 0.016)
      if noli.novaAcc < 0.033 then return end
      noli.novaAcc = 0

      local ch = localPlayer.Character
      if not (ch and ch.Parent and (ch.Name == "Noli" or ch:GetAttribute("CharacterName") == "Noli")) then return end

      local live = noli.projMod and noli.projMod.Projectiles
      if type(live) ~= "table" or next(live) == nil then
        if noli.prevNovaDist and next(noli.prevNovaDist) ~= nil then table.clear(noli.prevNovaDist) end
        return
      end
      local now = os.clock()
      if now - noli.lastNovaFireAt < 0.45 then return end

      local pf = workspaceService:FindFirstChild("Players")
      local sf = pf and pf:FindFirstChild("Survivors")
      if not sf then return end

      local prevMap = noli.prevNovaDist or {}
      noli.prevNovaDist = prevMap

      for id, p in pairs(live) do
        if not noli.detonatedIds[id] and type(p) == "table" then
          local mdl = p.Model
          local isNova = false
          local pPos = nil
          if typeof(mdl) == "Instance" and mdl.Parent then
            if mdl.Name == "Voidstar" or mdl.Name:find("Voidstar") or mdl.Name:find("Nova") then
              isNova = true
              local okP, posVal = pcall(function()
                return mdl:IsA("BasePart") and mdl.Position or mdl:GetPivot().Position
              end)
              if okP then pPos = posVal end
            end
          end
          if isNova and pPos then
            local bestD = math.huge
            for _, surv in ipairs(sf:GetChildren()) do
              if surv:IsA("Model") and not surv:GetAttribute("Undetectable") then
                local sHrp = surv:FindFirstChild("HumanoidRootPart")
                local sHum = surv:FindFirstChildOfClass("Humanoid")
                if sHrp and sHum and sHum.Health > 0 then
                  local d = (sHrp.Position - pPos).Magnitude
                  if d < bestD then bestD = d end
                end
              end
            end
            if bestD <= noli.novaRadius then
              local prevD = prevMap[id]
              local innerCore = noli.novaRadius * 0.65
              if bestD <= innerCore or (prevD ~= nil and bestD >= prevD - 0.08) then
                prevMap[id] = nil
                noli.detonatedIds[id] = now
                noli.lastNovaFireAt = now
                if remoteEvent then
                  remoteEvent:FireServer("UseActorAbility", { [1] = buffer.fromstring("\3\4\0\0\0Nova") })
                end
                return
              end
            end
            prevMap[id] = bestD
          end
        end
      end

      for id in pairs(prevMap) do
        if live[id] == nil then prevMap[id] = nil end
      end
      for id, t0 in pairs(noli.detonatedIds) do
        if live[id] == nil or (now - t0) > 10 then
          noli.detonatedIds[id] = nil
        end
      end
    end)
  end

  noli.stopNoliSuite = function()
    noli.rushCtrl = false
    noli.speedOn = false
    noli.rushAim = false
    syncNoliConfigs()
    unbindAimStep()
    clearCharConns()
    if noli.charAddedConn then pcall(function() noli.charAddedConn:Disconnect() end) noli.charAddedConn = nil end
    setAntiCrash(false)
    setAutoNova(false)
  end

  rawset(_G, "CS_NOLI", {
    setRushCtrl = function(v)
      noli.rushCtrl = v and true or false
      v2.set("a751NoliRushCtrl", noli.rushCtrl)
      syncNoliConfigs()
      syncNoliCharHook()
    end,
    setTurnStrength = function(n)
      noli.turnStrength = math.clamp(tonumber(n) or 5.0, 1.0, 16.0)
      v2.set("a751NoliTurnStr", noli.turnStrength)
      if noli.rushCtrl or noli.rushAim then syncNoliConfigs() end
    end,
    setRushAim = function(v)
      noli.rushAim = v and true or false
      v2.set("a751NoliRushAim", noli.rushAim)
      syncNoliConfigs()
      syncNoliCharHook()
      bindAimStepIfDashing()
    end,
    setSpeedOn = function(v)
      noli.speedOn = v and true or false
      v2.set("a751NoliSpdOn", noli.speedOn)
      syncNoliConfigs()
      syncNoliCharHook()
    end,
    setDashSpeed = function(n)
      noli.dashSpeed = math.clamp(tonumber(n) or 60, 45, 110)
      v2.set("a751NoliDashSpd", noli.dashSpeed)
      if noli.speedOn then syncNoliConfigs() end
    end,
    setAntiCrash = setAntiCrash,
    setAutoNova = setAutoNova,
    setNovaRadius = function(n)
      noli.novaRadius = math.clamp(tonumber(n) or 12, 6, 24)
      v2.set("a751NoliNovaRad", noli.novaRadius)
    end,
    get = function(k) return noli[k] end,
    stop = noli.stopNoliSuite,
  })

  local killerSelectBox = killerTab:AddLeftGroupbox("Killer Selector", "skull")
  local noliTabbox = killerTab:AddLeftTabbox("Noli Abilities")
  local noliSec = noliTabbox:AddTab("Rush")
  local noliNovaSec = noliTabbox:AddTab("Nova")
  Host.noliTabs = { rush = noliSec, nova = noliNovaSec }
  local nosTabbox = killerTab:AddLeftTabbox("Nosferatu Abilities")
  local nosMainSec = nosTabbox:AddTab("Bloodhook & Bats")
  local nosAscentSec = nosTabbox:AddTab("Ascension")
  local azTabbox = killerTab:AddLeftTabbox("Azure Abilities")
  local azSec = azTabbox:AddTab("Abilities & QTE")
  local function setKillerTabboxVis(tb, firstSubTab, vis)
    pcall(function()
      local h = (tb and (rawget(tb, "Holder") or rawget(tb, "BoxHolder") or rawget(tb, "Main")))
      if not (typeof(h) == "Instance" and h:IsA("GuiObject")) and firstSubTab then
        local c = rawget(firstSubTab, "Container") or rawget(firstSubTab, "Holder")
        if typeof(c) == "Instance" then
          local cur = c
          while cur.Parent and not cur.Parent:IsA("ScrollingFrame") do
            cur = cur.Parent
          end
          if cur and cur:IsA("GuiObject") then h = cur end
        end
      end
      if typeof(h) == "Instance" and h:IsA("GuiObject") then
        h.Visible = (vis == true)
      end
    end)
  end
  local curKillSel = "Noli"
  Host.killPanels = Host.killPanels or {}
  local function syncKillerBoxes(sel)
    curKillSel = sel
    for panelName, panel in pairs(Host.killPanels) do
      setKillerTabboxVis(panel.tabbox, panel.first, sel == panelName)
    end
    setKillerTabboxVis(noliTabbox, noliSec, sel == "Noli")
    setKillerTabboxVis(nosTabbox, nosMainSec, sel == "Nosferatu")
    setKillerTabboxVis(azTabbox, azSec, sel == "Azure")
  end
  Host.killRefresh = function() syncKillerBoxes(curKillSel) end
  killerSelectBox:AddDropdown("SelectKiller", {
    Text = "Select Killer",
    Values = { "Noli", "Nosferatu", "Azure", "1x1x1x1", "C00lKidd" },
    Default = "Noli",
    Multi = false,
    Callback = function(val)
      syncKillerBoxes(val)
    end,
  })
  task.defer(syncKillerBoxes, "Noli")
  CFG_UI["NoliRushCtrl"] = noliSec:AddToggle("NoliRushCtrl", {
    Text = "Void Rush Control",
    Default = noli.rushCtrl,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setRushCtrl(v) end)
    end,
  })
  CFG_UI["NoliTurnStr"] = noliSec:AddSlider("NoliTurnStr", {
    Text = "Void Rush Turn Strength",
    Min = 1.0,
    Max = 16.0,
    Default = noli.turnStrength,
    Rounding = 1,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setTurnStrength(n) end)
    end,
  })
  CFG_UI["NoliRushAim"] = noliSec:AddToggle("NoliRushAim", {
    Text = "Void Rush Aimbot",
    Default = noli.rushAim,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setRushAim(v) end)
    end,
  })
  CFG_UI["NoliSpdOn"] = noliSec:AddToggle("NoliSpdOn", {
    Text = "Void Rush Custom Speed",
    Default = noli.speedOn,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setSpeedOn(v) end)
    end,
  })
  CFG_UI["NoliDashSpd"] = noliSec:AddSlider("NoliDashSpd", {
    Text = "Void Rush Speed",
    Min = 45,
    Max = 110,
    Default = noli.dashSpeed,
    Rounding = 0,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setDashSpeed(n) end)
    end,
  })
  CFG_UI["NoliAntiCrash"] = noliSec:AddToggle("NoliAntiCrash", {
    Text = "Void Rush Anti-Crash",
    Default = noli.antiCrash,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setAntiCrash(v) end)
    end,
  })
  CFG_UI["NoliAutoNova"] = noliNovaSec:AddToggle("NoliAutoNova", {
    Text = "Auto Detonate Nova",
    Default = noli.autoNova,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setAutoNova(v) end)
    end,
  })
  CFG_UI["NoliNovaRad"] = noliNovaSec:AddSlider("NoliNovaRad", {
    Text = "Nova Detonate Radius (studs)",
    Min = 6,
    Max = 24,
    Default = noli.novaRadius,
    Rounding = 0,
    Callback = function(n)
      if uiBoot then return end
      pcall(function() _G.CS_NOLI.setNovaRadius(n) end)
    end,
  })

  if noli.rushCtrl or noli.speedOn then task.defer(syncNoliConfigs) end
  if noli.rushAim then task.defer(bindAimStepIfDashing) end
  if noli.antiCrash then task.defer(setAntiCrash, true) end
  if noli.autoNova then task.defer(setAutoNova, true) end

  -- [A751b] Nosferatu Suite (9 Controls) & Azure Suite (4 Controls)
  do
    local vimService = nil
    pcall(function() vimService = game:GetService("VirtualInputManager") end)

    local ka = {
      nosAutoQTE = v2.get("nosAutoQTE", false) and true or false,
      nosQteDelay = math.clamp(tonumber(v2.get("nosQteDelay", 85)) or 85, 20, 350),
      nosBatsAim = v2.get("nosBatsAim", false) and true or false,
      nosSpireCtrl = v2.get("nosSpireCtrl", false) and true or false,
      nosSpireTurn = math.clamp(tonumber(v2.get("nosSpireTurn", 28)) or 28, 10, 50),
      nosAscentCtrl = v2.get("nosAscentCtrl", false) and true or false,
      nosDiveTurn = math.clamp(tonumber(v2.get("nosDiveTurn", 14)) or 14, 4, 25),
      nosAscentAim = v2.get("nosAscentAim", false) and true or false,
      nosAscentTarget = tostring(v2.get("nosAscentTarget", "Nearest to Impact") or "Nearest to Impact"),
      azAutoQTE = v2.get("azAutoQTE", false) and true or false,
      azQteDelay = math.clamp(tonumber(v2.get("azQteDelay", 160)) or 160, 40, 400),
      azGrabAim = v2.get("azGrabAim", false) and true or false,
      azNoGrabStam = v2.get("azNoGrabStam", false) and true or false,
      savedNosConfigs = setmetatable({}, { __mode = "k" }),
      nosBatsThrowAnims = { ["128009545282102"] = true },
      nosDiveAnims = { ["115403107018365"] = true, ["124619925708292"] = true },
      batsThrowAt = 0,
      diveWindowUntil = 0,
      diveAimBound = false,
      azGrabBound = false,
      lastGrabNetAt = 0,
      hbConn = nil,
      charConns = {},
      mainCharConn = nil,
      qtePromptsSeen = setmetatable({}, { __mode = "k" }),
      actorsMod = nil,
      sprintingMod = nil,
      netMod = nil,
      mouseMod = nil,
      prevGetMousePos = nil,
      prevGetCamCF = nil,
      myGetMousePos = nil,
      myGetCamCF = nil,
      utilMod = nil,
      prevUtilMousePos = nil,
      prevUtilCamCF = nil,
      myUtilMousePos = nil,
      myUtilCamCF = nil,
      constructQteMod = nil,
      origConstructNew = nil,
      hookedConstructQte = false,
      azBehaviorMod = nil,
      origAzGrabStamFn = nil,
      hookedAzBehavior = false,
    }

    local KEYCODE_BY_CHAR = {
      W = Enum.KeyCode.W,
      A = Enum.KeyCode.A,
      S = Enum.KeyCode.S,
      D = Enum.KeyCode.D,
    }

    local function isLocalNosferatu(ch)
      ch = ch or localPlayer.Character
      if not (ch and ch.Parent and ch.Parent.Name == "Killers") then return false end
      local base = tostring(ch:GetAttribute("CharacterName") or ch.Name):gsub("^[!#]", "")
      return base == "Nosferatu" or base == "Nosferatwo"
    end

    local function isLocalAzure(ch)
      ch = ch or localPlayer.Character
      if not (ch and ch.Parent and ch.Parent.Name == "Killers") then return false end
      local base = tostring(ch:GetAttribute("CharacterName") or ch.Name):gsub("^[!#]", "")
      return base == "Azure"
    end

    local function getMyKillerActor()
      if not ka.actorsMod then
        local okA, aMod = pcall(function()
          return require(replicatedStorage.Modules.Gameplay.Actors)
        end)
        if okA and type(aMod) == "table" then ka.actorsMod = aMod end
      end
      local curActors = ka.actorsMod and ka.actorsMod.CurrentActors
      if type(curActors) ~= "table" then return nil end
      local myAct = curActors[localPlayer]
      if type(myAct) == "table" then return myAct end
      for _, act in pairs(curActors) do
        if type(act) == "table" and (act.Player == localPlayer or act.Rig == localPlayer.Character) then
          return act
        end
      end
      return nil
    end

    local function findNearestLivingSurvivorToPos(refPos, maxDist, originCheckPos)
      local pf = workspaceService:FindFirstChild("Players")
      local sf = pf and pf:FindFirstChild("Survivors")
      if not (sf and refPos) then return nil end
      local bestHrp, bestD = nil, math.huge
      local capD = maxDist or 160
      for _, surv in ipairs(sf:GetChildren()) do
        if surv:IsA("Model") and surv ~= localPlayer.Character and not surv:GetAttribute("Undetectable") then
          local sHrp = surv:FindFirstChild("HumanoidRootPart")
          local sHum = surv:FindFirstChildOfClass("Humanoid")
          if sHrp and sHum and sHum.Health > 0 then
            local checkD = originCheckPos and (sHrp.Position - originCheckPos).Magnitude or (sHrp.Position - refPos).Magnitude
            if checkD <= capD then
              local d = (sHrp.Position - refPos).Magnitude
              if d < bestD then
                bestD = d
                bestHrp = sHrp
              end
            end
          end
        end
      end
      return bestHrp
    end

    -- 1. Nosferatu Direct Config Patcher (Spire.TurnControl, Ascent.CanTurn, AscentBite.TurnSpeed)
    local function patchSingleNosConfig(cfgTbl, forceRestore)
      if type(cfgTbl) ~= "table" then return end
      if type(cfgTbl.Spire) ~= "table" and type(cfgTbl.Ascent) ~= "table" and type(cfgTbl.AscentBite) ~= "table" then
        return
      end
      local orig = ka.savedNosConfigs[cfgTbl]
      if not orig then
        orig = {
          spireTurn = (type(cfgTbl.Spire) == "table" and tonumber(cfgTbl.Spire.TurnControl)) or 10,
          ascentCanTurn = (type(cfgTbl.Ascent) == "table" and cfgTbl.Ascent.CanTurn == true) or false,
          diveTurn = (type(cfgTbl.AscentBite) == "table" and tonumber(cfgTbl.AscentBite.TurnSpeed)) or 4,
        }
        ka.savedNosConfigs[cfgTbl] = orig
      end
      local alive = (not forceRestore) and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
      if type(cfgTbl.Spire) == "table" then
        if alive and ka.nosSpireCtrl then
          cfgTbl.Spire.TurnControl = math.clamp(tonumber(ka.nosSpireTurn) or 28, 10, 50)
        else
          cfgTbl.Spire.TurnControl = orig.spireTurn
        end
      end
      if type(cfgTbl.Ascent) == "table" then
        if alive and ka.nosAscentCtrl then
          cfgTbl.Ascent.CanTurn = true
        else
          cfgTbl.Ascent.CanTurn = orig.ascentCanTurn
        end
      end
      if type(cfgTbl.AscentBite) == "table" then
        if alive and ka.nosAscentCtrl then
          cfgTbl.AscentBite.TurnSpeed = math.clamp(tonumber(ka.nosDiveTurn) or 14, 4, 25)
        else
          cfgTbl.AscentBite.TurnSpeed = orig.diveTurn
        end
      end
    end

    local nosCatalogHarvested = false
    local nosConfigTables = setmetatable({}, { __mode = "k" })

    local function extractNosAnimIds(val, outSet, depth)
      if (depth or 0) > 3 or val == nil then return end
      if type(val) == "string" or type(val) == "number" then
        local id = tostring(val):match("%d+")
        if id then outSet[id] = true end
      elseif typeof(val) == "Instance" and val:IsA("Animation") then
        local id = tostring(val.AnimationId):match("%d+")
        if id then outSet[id] = true end
      elseif type(val) == "table" then
        for _, v in pairs(val) do
          extractNosAnimIds(v, outSet, (depth or 0) + 1)
        end
      end
    end

    local function syncNosferatuConfigs(forceRestore)
      pcall(function()
        if not nosCatalogHarvested then
          local assets = replicatedStorage:FindFirstChild("Assets")
          if assets then
            local function processNosCfg(cfgMod)
              if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
              local ok, cfg = pcall(require, cfgMod)
              if not (ok and type(cfg) == "table") then return end
              if type(cfg.Spire) == "table" or type(cfg.Ascent) == "table" or type(cfg.AscentBite) == "table" then
                nosConfigTables[cfg] = true
                patchSingleNosConfig(cfg, forceRestore)
              end
              if type(cfg.Animations) == "table" then
                for k, v in pairs(cfg.Animations) do
                  local kl = tostring(k):lower()
                  if kl:find("batsthrow", 1, true) then
                    extractNosAnimIds(v, ka.nosBatsThrowAnims, 0)
                  elseif kl:find("batbite", 1, true) then
                    extractNosAnimIds(v, ka.nosDiveAnims, 0)
                  end
                end
              end
            end
            local killers = assets:FindFirstChild("Killers")
            local nosBase = killers and killers:FindFirstChild("Nosferatu")
            if nosBase then processNosCfg(nosBase:FindFirstChild("Config")) end
            local skins = assets:FindFirstChild("Skins")
            local sKillers = skins and skins:FindFirstChild("Killers")
            local nosSkins = sKillers and sKillers:FindFirstChild("Nosferatu")
            if nosSkins then
              for _, sk in ipairs(nosSkins:GetChildren()) do
                processNosCfg(sk:FindFirstChild("Config"))
              end
            end
            nosCatalogHarvested = true
          end
        else
          for cTbl in pairs(nosConfigTables) do
            patchSingleNosConfig(cTbl, forceRestore)
          end
        end

        local act = getMyKillerActor()
        if act and isLocalNosferatu(act.Rig or localPlayer.Character) and type(act.Config) == "table" then
          patchSingleNosConfig(act.Config, forceRestore)
        end

        for cfgTbl in pairs(ka.savedNosConfigs) do
          patchSingleNosConfig(cfgTbl, forceRestore)
        end
      end)
    end

    -- 2. Hunter's Feast (Bats) Redirect Silent Aim
    local function extractBatsInstPos(inst)
      if not (inst and inst.Parent) then return nil end
      if inst:IsA("BasePart") then return inst.Position end
      local okP, pos = pcall(function() return inst:GetPivot().Position end)
      if okP and typeof(pos) == "Vector3" then return pos end
      return nil
    end

    ka.findActiveBatsPosition = function(myHrp)
      local cachedInst = ka.activeBatsInst
      if cachedInst and cachedInst.Parent then
        local cachedPos = extractBatsInstPos(cachedInst)
        if cachedPos then return cachedPos, true end
      end
      ka.activeBatsInst = nil
      local now = os.clock()
      local elapsed = now - (ka.batsThrowAt or 0)
      if elapsed <= 6.5 or (now - (ka._lastBatsScanAt or 0)) >= 0.15 then
        ka._lastBatsScanAt = now
        local mp = workspaceService:FindFirstChild("Map")
        local ing = mp and mp:FindFirstChild("Ingame")
        if ing then
          for _, ch in ipairs(ing:GetChildren()) do
            local nm = ch.Name
            if nm == "Bats" or nm:find("Bats", 1, true) then
              local pos = extractBatsInstPos(ch)
              if pos then
                ka.activeBatsInst = ch
                return pos, true
              end
            elseif ch:IsA("BasePart") then
              local snd = ch:FindFirstChildOfClass("Sound")
              if snd and snd.IsPlaying and tostring(snd.SoundId):find("104283479568709", 1, true) then
                ka.activeBatsInst = ch
                return ch.Position, true
              end
            end
          end
        end
      end
      if elapsed >= 0.28 and elapsed <= 5.5 and myHrp then
        return myHrp.Position + myHrp.CFrame.LookVector * 12, true
      end
      return nil, false
    end

    local function computeNosBatsRedirectAimPos()
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ka.nosBatsAim) then
        return nil, nil
      end
      local now = os.clock()
      if now - (ka._lastBatsAimCalcAt or 0) < 0.015 then
        return ka._cachedBatsAimPos, ka._cachedBatsMyHrp
      end
      ka._lastBatsAimCalcAt = now
      ka._cachedBatsAimPos, ka._cachedBatsMyHrp = nil, nil
      local ch = localPlayer.Character
      if not isLocalNosferatu(ch) then
        return nil, nil
      end
      local myHrp = ch:FindFirstChild("HumanoidRootPart")
      local hum = ch:FindFirstChildOfClass("Humanoid")
      if not (myHrp and hum and hum.Health > 0) then
        return nil, nil
      end
      local batsOrigin, active = ka.findActiveBatsPosition(myHrp)
      if not (active and batsOrigin) then
        return nil, nil
      end
      local sHrp = findNearestLivingSurvivorToPos(batsOrigin, 180, myHrp.Position)
      if not sHrp then
        return nil, nil
      end
      local dist = (sHrp.Position - batsOrigin).Magnitude
      local sVel = sHrp.AssemblyLinearVelocity
      local flatVel = Vector3.new(sVel.X, 0, sVel.Z)
      if flatVel.Magnitude > 85 then flatVel = flatVel.Unit * 85 end
      local tFlight = math.clamp(dist / 120, 0.02, 1.2)
      local aimPoint = sHrp.Position + flatVel * tFlight
      ka._cachedBatsAimPos, ka._cachedBatsMyHrp = aimPoint, myHrp
      return aimPoint, myHrp
    end

    local function restoreNosSilentAimHooks()
      if ka.mouseMod and ka.myGetMousePos then
        pcall(function()
          if ka.mouseMod.GetMousePos == ka.myGetMousePos and ka.prevGetMousePos then
            ka.mouseMod.GetMousePos = ka.prevGetMousePos
          end
          if ka.mouseMod.GetCameraCFrame == ka.myGetCamCF and ka.prevGetCamCF then
            ka.mouseMod.GetCameraCFrame = ka.prevGetCamCF
          end
        end)
      end
      if ka.utilMod and ka.myUtilMousePos then
        pcall(function()
          if ka.utilMod.GetPlayerMousePosition == ka.myUtilMousePos and ka.prevUtilMousePos then
            ka.utilMod.GetPlayerMousePosition = ka.prevUtilMousePos
          end
          if ka.utilMod.GetPlayerCameraCFrame == ka.myUtilCamCF and ka.prevUtilCamCF then
            ka.utilMod.GetPlayerCameraCFrame = ka.prevUtilCamCF
          end
        end)
      end
    end

    local function syncNosSilentAimHooks()
      local want = ka.nosBatsAim and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
      if not want then
        restoreNosSilentAimHooks()
        return
      end
      pcall(function()
        if not ka.mouseMod then
          local sys = replicatedStorage:FindFirstChild("Systems")
          local ply = sys and sys:FindFirstChild("Player")
          local misc = ply and ply:FindFirstChild("Miscellaneous")
          local mpMod = misc and misc:FindFirstChild("GetPlayerMousePosition")
          if mpMod and mpMod:IsA("ModuleScript") then
            local okM, mTbl = pcall(require, mpMod)
            if okM and type(mTbl) == "table" then ka.mouseMod = mTbl end
          end
        end
        local mMod = ka.mouseMod
        if type(mMod) == "table" then
          if type(mMod.GetMousePos) == "function" and mMod.GetMousePos ~= ka.myGetMousePos then
            ka.prevGetMousePos = mMod.GetMousePos
            ka.myGetMousePos = function(...)
              local aimPoint = computeNosBatsRedirectAimPos()
              if aimPoint then return aimPoint end
              return ka.prevGetMousePos(...)
            end
            mMod.GetMousePos = ka.myGetMousePos
          end
          if type(mMod.GetCameraCFrame) == "function" and mMod.GetCameraCFrame ~= ka.myGetCamCF then
            ka.prevGetCamCF = mMod.GetCameraCFrame
            ka.myGetCamCF = function(...)
              local origCF = ka.prevGetCamCF(...)
              local aimPoint, myHrp = computeNosBatsRedirectAimPos()
              if aimPoint and myHrp then
                local cam = workspaceService.CurrentCamera
                local camPos = (cam and cam.CFrame.Position) or (typeof(origCF) == "CFrame" and origCF.Position) or myHrp.Position
                local delta = aimPoint - camPos
                if delta.Magnitude > 0.05 then
                  return CFrame.lookAt(camPos, camPos + delta.Unit)
                end
              end
              return origCF
            end
            mMod.GetCameraCFrame = ka.myGetCamCF
          end
        end
      end)

      pcall(function()
        if not ka.utilMod then
          local mods = replicatedStorage:FindFirstChild("Modules")
          local utils = mods and mods:FindFirstChild("Utilities")
          local uMod = utils and utils:FindFirstChild("Util")
          if uMod and uMod:IsA("ModuleScript") then
            local okU, uTbl = pcall(require, uMod)
            if okU and type(uTbl) == "table" then ka.utilMod = uTbl end
          end
        end
        local uMod = ka.utilMod
        if type(uMod) == "table" then
          if type(uMod.GetPlayerMousePosition) == "function" and uMod.GetPlayerMousePosition ~= ka.myUtilMousePos then
            ka.prevUtilMousePos = uMod.GetPlayerMousePosition
            ka.myUtilMousePos = function(selfArg, plrArg, ...)
              local targetPlr = (plrArg == nil and typeof(selfArg) == "Instance") and selfArg or plrArg
              if targetPlr == nil or targetPlr == localPlayer then
                local aimPoint = computeNosBatsRedirectAimPos()
                if aimPoint then return aimPoint end
              end
              return ka.prevUtilMousePos(selfArg, plrArg, ...)
            end
            uMod.GetPlayerMousePosition = ka.myUtilMousePos
          end
          if type(uMod.GetPlayerCameraCFrame) == "function" and uMod.GetPlayerCameraCFrame ~= ka.myUtilCamCF then
            ka.prevUtilCamCF = uMod.GetPlayerCameraCFrame
            ka.myUtilCamCF = function(selfArg, plrArg, ...)
              local origCF = ka.prevUtilCamCF(selfArg, plrArg, ...)
              local targetPlr = (plrArg == nil and typeof(selfArg) == "Instance") and selfArg or plrArg
              if targetPlr == nil or targetPlr == localPlayer then
                local aimPoint, myHrp = computeNosBatsRedirectAimPos()
                if aimPoint and myHrp then
                  local cam = workspaceService.CurrentCamera
                  local camPos = (cam and cam.CFrame.Position) or (typeof(origCF) == "CFrame" and origCF.Position) or myHrp.Position
                  local delta = aimPoint - camPos
                  if delta.Magnitude > 0.05 then
                    return CFrame.lookAt(camPos, camPos + delta.Unit)
                  end
                end
              end
              return origCF
            end
            uMod.GetPlayerCameraCFrame = ka.myUtilCamCF
          end
        end
      end)
    end

    -- 3. Nosferatu Ascension Dive Aimbot (CSNosDiveAim)
    local NOS_DIVE_STEP = "CSNosDiveAim"

    local function unbindNosDiveAim()
      local wasBound = ka.diveAimBound
      ka.diveAimBound = false
      pcall(function() runService:UnbindFromRenderStep(NOS_DIVE_STEP) end)
      if wasBound or a724RotLocks["nos_dive"] then
        pcall(function()
          local ch = localPlayer.Character
          local hum = ch and ch:FindFirstChildOfClass("Humanoid")
          a724RotUnlock(hum, "nos_dive")
        end)
      end
    end

    ka.stepNosDiveAim = function()
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ka.nosAscentAim) then
        unbindNosDiveAim()
        return
      end
      local ch = localPlayer.Character
      if not isLocalNosferatu(ch) then
        unbindNosDiveAim()
        return
      end
      local myHrp = ch:FindFirstChild("HumanoidRootPart")
      local hum = ch:FindFirstChildOfClass("Humanoid")
      if not (myHrp and hum and hum.Health > 0) then
        unbindNosDiveAim()
        return
      end
      local act = getMyKillerActor()
      local st = act and type(act.State) == "table" and act.State or nil
      local isSlashing = (st and st.Slashing == true) or (os.clock() <= (ka.diveWindowUntil or 0))
      if not isSlashing then
        unbindNosDiveAim()
        return
      end
      local refPos = myHrp.Position
      if ka.nosAscentTarget == "Nearest to Impact" and act and type(act.Instances) == "table" then
        local diveInd = act.Instances.DiveIndicator
        local indTarget = (type(diveInd) == "table" or typeof(diveInd) == "Instance") and diveInd.Target or nil
        if typeof(indTarget) == "Instance" then
          local okP, tPos = pcall(function()
            return indTarget:IsA("BasePart") and indTarget.Position or indTarget:GetPivot().Position
          end)
          if okP and tPos then refPos = tPos end
        end
      end
      local sHrp = findNearestLivingSurvivorToPos(refPos, 160, myHrp.Position)
      if not sHrp then
        if a724RotLocks["nos_dive"] then a724RotUnlock(hum, "nos_dive") end
        return
      end
      local diveSpd = tonumber(act and act.Config and act.Config.AscentBite and act.Config.AscentBite.Speed) or 100
      local dist = (sHrp.Position - myHrp.Position).Magnitude
      local sVel = sHrp.AssemblyLinearVelocity
      local flatVel = Vector3.new(sVel.X, 0, sVel.Z)
      local leadT = math.clamp(dist / math.max(diveSpd, 40), 0.02, 0.45)
      local aimPos = sHrp.Position + flatVel * leadT
      local flatDir = Vector3.new(aimPos.X - myHrp.Position.X, 0, aimPos.Z - myHrp.Position.Z)
      if flatDir.Magnitude > 0.05 then
        a724RotLock(hum, "nos_dive")
        pcall(function() myHrp.AssemblyAngularVelocity = Vector3.zero end)
        myHrp.CFrame = CFrame.lookAt(myHrp.Position, Vector3.new(aimPos.X, myHrp.Position.Y, aimPos.Z))
      end
      local bv = myHrp:FindFirstChildOfClass("BodyVelocity")
      if bv and bv.Velocity.Magnitude > 5 then
        local dir3D = aimPos - myHrp.Position
        if dir3D.Magnitude > 0.1 then
          bv.Velocity = dir3D.Unit * diveSpd
        end
      end
    end

    local function ensureNosDiveAimBound()
      if not ka.diveAimBound and ka.nosAscentAim and __PLUS_GEN_ALIVE and not _G.__CS_KILLED then
        ka.diveAimBound = true
        pcall(function()
          runService:UnbindFromRenderStep(NOS_DIVE_STEP)
          runService:BindToRenderStep(NOS_DIVE_STEP, Enum.RenderPriority.Character.Value + 12, ka.stepNosDiveAim)
        end)
      end
    end

    -- 4. Azure Enstrangle (Grab) Aimbot (CSAzureGrabAim)
    local AZ_GRAB_STEP = "CSAzureGrabAim"

    local function unbindAzGrabAim()
      local wasBound = ka.azGrabBound
      ka.azGrabBound = false
      pcall(function() runService:UnbindFromRenderStep(AZ_GRAB_STEP) end)
      if wasBound or a724RotLocks["az_grab"] then
        pcall(function()
          local ch = localPlayer.Character
          local hum = ch and ch:FindFirstChildOfClass("Humanoid")
          a724RotUnlock(hum, "az_grab")
        end)
      end
    end

    ka.stepAzGrabAim = function()
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ka.azGrabAim) then
        unbindAzGrabAim()
        return
      end
      local ch = localPlayer.Character
      if not isLocalAzure(ch) then
        unbindAzGrabAim()
        return
      end
      local myHrp = ch:FindFirstChild("HumanoidRootPart")
      local hum = ch:FindFirstChildOfClass("Humanoid")
      if not (myHrp and hum and hum.Health > 0) then
        unbindAzGrabAim()
        return
      end
      local act = getMyKillerActor()
      local st = act and type(act.State) == "table" and act.State or nil
      if not (st and st.GrabAimingSequence == true) then
        unbindAzGrabAim()
        return
      end
      local hookRange = tonumber(act and act.Config and act.Config.HookRange) or 60
      local hookSpd = tonumber(act and act.Config and act.Config.HookSpeed) or 270
      local sHrp = findNearestLivingSurvivorToPos(myHrp.Position, hookRange, myHrp.Position)
      if not sHrp then return end
      local dist = (sHrp.Position - myHrp.Position).Magnitude
      local sVel = sHrp.AssemblyLinearVelocity
      local flatVel = Vector3.new(sVel.X, 0, sVel.Z)
      local tFlight = math.clamp(dist / math.max(hookSpd, 60), 0.01, 0.35)
      local aimPos = sHrp.Position + flatVel * tFlight
      st.CameraLookPosition = aimPos
      local lookCF = CFrame.lookAt(myHrp.Position, Vector3.new(aimPos.X, myHrp.Position.Y, aimPos.Z))
      local align = myHrp:FindFirstChildOfClass("AlignOrientation")
      if align then
        pcall(function() align.CFrame = lookCF end)
      end
      a724RotLock(hum, "az_grab")
      myHrp.CFrame = lookCF
      local now = os.clock()
      if now - (ka.lastGrabNetAt or 0) >= 0.03 then
        ka.lastGrabNetAt = now
        if not ka.netMod then
          pcall(function() ka.netMod = require(replicatedStorage.Modules.Network.Network) end)
        end
        if type(ka.netMod) == "table" and type(ka.netMod.FireServerConnection) == "function" then
          pcall(function()
            ka.netMod:FireServerConnection(localPlayer.Name .. "AzureUpdateCameraLookVector", "UREMOTE_EVENT", aimPos)
          end)
        end
      end
    end

    ka.ensureAzGrabAimBound = function()
      if not ka.azGrabBound and ka.azGrabAim and __PLUS_GEN_ALIVE and not _G.__CS_KILLED then
        ka.azGrabBound = true
        pcall(function()
          runService:UnbindFromRenderStep(AZ_GRAB_STEP)
          runService:BindToRenderStep(AZ_GRAB_STEP, Enum.RenderPriority.Last.Value + 1, ka.stepAzGrabAim)
        end)
      end
    end

    -- 5. Azure ConstructQTE Hook & Grab Stamina Protection
    local function syncAzureHooks()
      local alive = __PLUS_GEN_ALIVE and not _G.__CS_KILLED
      if alive and ka.azAutoQTE then
        if not ka.hookedConstructQte then
          pcall(function()
            local assets = replicatedStorage:FindFirstChild("Assets")
            local killers = assets and assets:FindFirstChild("Killers")
            local azDir = killers and killers:FindFirstChild("Azure")
            local cfgMod = azDir and azDir:FindFirstChild("Config")
            local wkFolder = cfgMod and cfgMod:FindFirstChild("cl_WorkaroundModules")
            local qteScript = wkFolder and wkFolder:FindFirstChild("cl_ConstructQTE")
            if qteScript and qteScript:IsA("ModuleScript") then
              local okQ, qMod = pcall(require, qteScript)
              if okQ and type(qMod) == "table" and type(qMod.new) == "function" then
                ka.constructQteMod = qMod
                ka.origConstructNew = ka.origConstructNew or qMod.new
                qMod.new = function(...)
                  local qteObj = ka.origConstructNew(...)
                  if ka.azAutoQTE and __PLUS_GEN_ALIVE and not _G.__CS_KILLED and type(qteObj) == "table" then
                    task.spawn(function()
                      task.wait(0.10)
                      for _ = 1, 3 do
                        local stepSec = math.clamp(tonumber(ka.azQteDelay) or 160, 40, 400) / 1000
                        task.wait(stepSec)
                        if not (ka.azAutoQTE and __PLUS_GEN_ALIVE and not _G.__CS_KILLED and type(qteObj) == "table" and qteObj.Maid and qteObj.UI) then
                          return
                        end
                        if type(qteObj.UI) == "table" and type(qteObj.UI.PlayHitSound) == "function" then
                          pcall(function() qteObj.UI:PlayHitSound() end)
                        end
                        if type(qteObj.AddProgress) == "function" then
                          pcall(function() qteObj:AddProgress(34) end)
                        end
                      end
                    end)
                  end
                  return qteObj
                end
                ka.hookedConstructQte = true
              end
            end
          end)
        end
      elseif ka.hookedConstructQte and ka.constructQteMod and ka.origConstructNew then
        pcall(function() ka.constructQteMod.new = ka.origConstructNew end)
        ka.hookedConstructQte = false
      end

      if alive and ka.azNoGrabStam then
        if not ka.hookedAzBehavior then
          pcall(function()
            local assets = replicatedStorage:FindFirstChild("Assets")
            local killers = assets and assets:FindFirstChild("Killers")
            local azDir = killers and killers:FindFirstChild("Azure")
            local behScript = azDir and azDir:FindFirstChild("Behavior")
            if behScript and behScript:IsA("ModuleScript") then
              local okB, bMod = pcall(require, behScript)
              if okB and type(bMod) == "table" and type(bMod.lcl_SetGrabStaminaRegenReduction) == "function" then
                ka.azBehaviorMod = bMod
                ka.origAzGrabStamFn = ka.origAzGrabStamFn or bMod.lcl_SetGrabStaminaRegenReduction
                bMod.lcl_SetGrabStaminaRegenReduction = function(selfArg, actorArg, reduceFlag, ...)
                  if ka.azNoGrabStam and __PLUS_GEN_ALIVE and not _G.__CS_KILLED and reduceFlag == true then
                    return ka.origAzGrabStamFn(selfArg, actorArg, false, ...)
                  end
                  return ka.origAzGrabStamFn(selfArg, actorArg, reduceFlag, ...)
                end
                ka.hookedAzBehavior = true
              end
            end
          end)
        end
      elseif ka.hookedAzBehavior and ka.azBehaviorMod and ka.origAzGrabStamFn then
        pcall(function() ka.azBehaviorMod.lcl_SetGrabStaminaRegenReduction = ka.origAzGrabStamFn end)
        ka.hookedAzBehavior = false
      end
    end

    -- 6. Bloodhook QTE & Event-Driven State Watcher Loop
    local syncNosAzHbLoop

    local function stepBloodhookQTE()
      if not ka.nosAutoQTE then return end
      local qteFrame = ka.activeQteFrame
      if not (qteFrame and qteFrame.Parent) then
        ka.activeQteFrame = nil
        return
      end
      local tempUi = qteFrame.Parent
      local pcRef = qteFrame:FindFirstChild("PC")
      for _, v12 in ipairs(qteFrame:GetChildren()) do
        if v12 ~= pcRef and v12:IsA("GuiObject") and v12.Visible and not ka.qtePromptsSeen[v12] then
          local posOk = (v12.Position.X.Scale < 0.65)
          local transOk = true
          if v12:IsA("ImageLabel") or v12:IsA("ImageButton") then
            transOk = (v12.ImageTransparency < 0.25)
          end
          if posOk and transOk then
            ka.qtePromptsSeen[v12] = true
            local waitSec = math.clamp(tonumber(ka.nosQteDelay) or 85, 20, 350) / 1000
            task.delay(waitSec, function()
              if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ka.nosAutoQTE) then return end
              if not (qteFrame and qteFrame.Parent == tempUi and v12 and v12.Parent == qteFrame and v12.Visible) then
                return
              end
              if v12:IsA("GuiButton") and type(firesignal) == "function" then
                pcall(function()
                  if v12.MouseButton1Click then firesignal(v12.MouseButton1Click) end
                  if v12.Activated then firesignal(v12.Activated) end
                end)
              end
              local tl = v12:FindFirstChild("TextLabel") or v12:FindFirstChildWhichIsA("TextLabel", true)
              local kChar = tl and tostring(tl.Text or ""):upper():match("[WASD]") or nil
              local keyCode = kChar and KEYCODE_BY_CHAR[kChar] or nil
              if keyCode and vimService then
                local wasHeld = false
                pcall(function() wasHeld = userInputService:IsKeyDown(keyCode) end)
                pcall(function() vimService:SendKeyEvent(true, keyCode, false, game) end)
                task.delay(0.025, function()
                  if not wasHeld and vimService then
                    pcall(function() vimService:SendKeyEvent(false, keyCode, false, game) end)
                  end
                end)
              end
            end)
          end
        end
      end
    end

    local function stopNosAzHb()
      if ka.hbConn then
        local c = ka.hbConn
        ka.hbConn = nil
        pcall(function() c:Disconnect() end)
      end
    end

    local function shouldRunNosAzHb()
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return false end
      if ka.nosAutoQTE and ka.activeQteFrame and ka.activeQteFrame.Parent then
        return true
      end
      local ch = localPlayer.Character
      if isLocalNosferatu(ch) and ka.nosAscentAim then
        return true
      end
      if isLocalAzure(ch) and (ka.azGrabAim or ka.azNoGrabStam) then
        return true
      end
      return false
    end

    ka.stepNosAzHeartbeat = function()
      if not shouldRunNosAzHb() then
        stopNosAzHb()
        return
      end
      if ka.nosAutoQTE and ka.activeQteFrame then
        stepBloodhookQTE()
      end
      local ch = localPlayer.Character
      if isLocalNosferatu(ch) then
        if ka.nosAscentAim then
          local act = getMyKillerActor()
          local st = act and type(act.State) == "table" and act.State or nil
          if (st and st.Slashing == true) or (os.clock() <= (ka.diveWindowUntil or 0)) then
            ensureNosDiveAimBound()
          elseif ka.diveAimBound then
            unbindNosDiveAim()
          end
        end
      elseif isLocalAzure(ch) then
        local act = getMyKillerActor()
        local st = act and type(act.State) == "table" and act.State or nil
        if ka.azGrabAim then
          if st and st.GrabAimingSequence == true then
            ka.ensureAzGrabAimBound()
          elseif ka.azGrabBound then
            unbindAzGrabAim()
          end
        end
        if ka.azNoGrabStam then
          if not ka.sprintingMod then
            pcall(function()
              ka.sprintingMod = require(replicatedStorage.Systems.Character.Game.Sprinting)
            end)
          end
          if type(ka.sprintingMod) == "table" and type(ka.sprintingMod.StaminaGain) == "number" then
            local fullGain = (act and type(act.Cache) == "table" and tonumber(act.Cache.AzureGrabStaminaGain))
              or (act and type(act.Config) == "table" and tonumber(act.Config.StaminaGain))
              or 21
            if ka.sprintingMod.StaminaGain < fullGain * 0.8 then
              ka.sprintingMod.StaminaGain = fullGain
            end
          end
        end
      end
    end

    syncNosAzHbLoop = function()
      if shouldRunNosAzHb() then
        if not ka.hbConn then
          ka.hbConn = runService.Heartbeat:Connect(ka.stepNosAzHeartbeat)
        end
      else
        stopNosAzHb()
      end
    end

    local function clearQteUiConns()
      ka.activeQteFrame = nil
      if ka.qteUiConns then
        for i = #ka.qteUiConns, 1, -1 do
          local c = ka.qteUiConns[i]
          ka.qteUiConns[i] = nil
          pcall(function() c:Disconnect() end)
        end
      end
    end

    local function bindQteUiWatchers()
      clearQteUiConns()
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ka.nosAutoQTE) then return end
      ka.qteUiConns = ka.qteUiConns or {}
      local pg = localPlayer:FindFirstChild("PlayerGui")
      if not pg then return end
      local function onQteCandidate(inst)
        if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ka.nosAutoQTE) then return end
        if inst and inst.Name == "QTE" and inst.Parent then
          ka.activeQteFrame = inst
          syncNosAzHbLoop()
          pcall(stepBloodhookQTE)
        end
      end
      local hookedTempUi = nil
      local function bindTempUiFolder(tempUi)
        if not (tempUi and tempUi.Parent == pg) or hookedTempUi == tempUi then return end
        hookedTempUi = tempUi
        ka.qteUiConns[#ka.qteUiConns + 1] = tempUi.ChildAdded:Connect(onQteCandidate)
        ka.qteUiConns[#ka.qteUiConns + 1] = tempUi.ChildRemoved:Connect(function(ch)
          if ch == ka.activeQteFrame or ch.Name == "QTE" then
            ka.activeQteFrame = tempUi:FindFirstChild("QTE")
            syncNosAzHbLoop()
          end
        end)
        local curQte = tempUi:FindFirstChild("QTE")
        if curQte then onQteCandidate(curQte) end
      end
      local tempUi0 = pg:FindFirstChild("TemporaryUI")
      if tempUi0 then bindTempUiFolder(tempUi0) end
      ka.qteUiConns[#ka.qteUiConns + 1] = pg.ChildAdded:Connect(function(ch)
        if ch.Name == "TemporaryUI" then
          task.defer(bindTempUiFolder, ch)
        end
      end)
    end

    local function clearNosAzCharConns()
      for i = #ka.charConns, 1, -1 do
        local c = ka.charConns[i]
        ka.charConns[i] = nil
        pcall(function() c:Disconnect() end)
      end
    end

    local function hookNosAzCharacter(ch)
      clearNosAzCharConns()
      unbindNosDiveAim()
      unbindAzGrabAim()
      ka.activeBatsInst = nil
      if not (ch and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then
        syncNosAzHbLoop()
        return
      end
      local function onRoleOrParentChanged()
        if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
        if isLocalNosferatu(ch) and (ka.nosSpireCtrl or ka.nosAscentCtrl) then
          syncNosferatuConfigs(false)
        end
        syncNosAzHbLoop()
      end
      ka.charConns[#ka.charConns + 1] = ch.AncestryChanged:Connect(onRoleOrParentChanged)
      ka.charConns[#ka.charConns + 1] = ch:GetAttributeChangedSignal("CharacterName"):Connect(onRoleOrParentChanged)
      syncNosAzHbLoop()
      task.spawn(function()
        local hum = ch:FindFirstChildOfClass("Humanoid") or ch:WaitForChild("Humanoid", 5)
        local animator = hum and (hum:FindFirstChildOfClass("Animator") or hum:WaitForChild("Animator", 5))
        if not (ch.Parent and localPlayer.Character == ch and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
        if isLocalNosferatu(ch) and (ka.nosSpireCtrl or ka.nosAscentCtrl) then
          syncNosferatuConfigs(false)
        end
        syncNosAzHbLoop()
        if animator then
          ka.charConns[#ka.charConns + 1] = animator.AnimationPlayed:Connect(function(track)
            if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
            if not isLocalNosferatu(ch) then return end
            local anim = track and track.Animation
            local aid = anim and tostring(anim.AnimationId):match("%d+")
            local aName = ((anim and anim.Name) or (track and track.Name) or ""):lower()
            if (aid and ka.nosBatsThrowAnims[aid]) or aName:find("batsthrow", 1, true) then
              ka.batsThrowAt = os.clock()
              ka.activeBatsInst = nil
              if ka.nosBatsAim then syncNosSilentAimHooks() end
            elseif (aid and ka.nosDiveAnims[aid]) or aName:find("batbite", 1, true) then
              ka.diveWindowUntil = os.clock() + 2.2
              if ka.nosAscentAim then ensureNosDiveAimBound() end
            end
          end)
        end
      end)
    end

    local function syncNosAzureState()
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
      syncNosferatuConfigs(false)
      syncNosSilentAimHooks()
      syncAzureHooks()
      bindQteUiWatchers()
      if not ka.nosAscentAim then unbindNosDiveAim() end
      if not ka.azGrabAim then unbindAzGrabAim() end
      local anyCharHookNeeded = ka.nosBatsAim or ka.nosSpireCtrl or ka.nosAscentCtrl or ka.nosAscentAim or ka.azGrabAim or ka.azNoGrabStam
      if anyCharHookNeeded then
        if not ka.mainCharConn then
          ka.mainCharConn = localPlayer.CharacterAdded:Connect(function(ch)
            if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
            clearNosAzCharConns()
            unbindNosDiveAim()
            unbindAzGrabAim()
            syncNosAzHbLoop()
            task.delay(0.5, function()
              if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and localPlayer.Character == ch then
                hookNosAzCharacter(ch)
                bindQteUiWatchers()
              end
            end)
          end)
        end
        if localPlayer.Character and #ka.charConns == 0 then
          hookNosAzCharacter(localPlayer.Character)
        end
      else
        clearNosAzCharConns()
        if ka.mainCharConn then
          pcall(function() ka.mainCharConn:Disconnect() end)
          ka.mainCharConn = nil
        end
      end
      syncNosAzHbLoop()
    end

    ka.stopNosAzureSuite = function()
      ka.nosAutoQTE = false
      ka.nosBatsAim = false
      ka.nosSpireCtrl = false
      ka.nosAscentCtrl = false
      ka.nosAscentAim = false
      ka.azAutoQTE = false
      ka.azGrabAim = false
      ka.azNoGrabStam = false
      ka.activeBatsInst = nil
      stopNosAzHb()
      clearQteUiConns()
      unbindNosDiveAim()
      unbindAzGrabAim()
      clearNosAzCharConns()
      if ka.mainCharConn then
        pcall(function() ka.mainCharConn:Disconnect() end)
        ka.mainCharConn = nil
      end
      syncNosferatuConfigs(true)
      restoreNosSilentAimHooks()
      syncAzureHooks()
      table.clear(ka.qtePromptsSeen)
    end

    rawset(_G, "CS_NOS_AZ", {
      setNosAutoQTE = function(v) ka.nosAutoQTE = v and true or false v2.set("nosAutoQTE", ka.nosAutoQTE) syncNosAzureState() end,
      setNosQteDelay = function(n) ka.nosQteDelay = math.clamp(tonumber(n) or 85, 20, 350) v2.set("nosQteDelay", ka.nosQteDelay) end,
      setNosBatsAim = function(v) ka.nosBatsAim = v and true or false v2.set("nosBatsAim", ka.nosBatsAim) syncNosAzureState() end,
      setNosSpireCtrl = function(v) ka.nosSpireCtrl = v and true or false v2.set("nosSpireCtrl", ka.nosSpireCtrl) syncNosAzureState() end,
      setNosSpireTurn = function(n) ka.nosSpireTurn = math.clamp(tonumber(n) or 28, 10, 50) v2.set("nosSpireTurn", ka.nosSpireTurn) if ka.nosSpireCtrl then syncNosferatuConfigs(false) end end,
      setNosAscentCtrl = function(v) ka.nosAscentCtrl = v and true or false v2.set("nosAscentCtrl", ka.nosAscentCtrl) syncNosAzureState() end,
      setNosDiveTurn = function(n) ka.nosDiveTurn = math.clamp(tonumber(n) or 14, 4, 25) v2.set("nosDiveTurn", ka.nosDiveTurn) if ka.nosAscentCtrl then syncNosferatuConfigs(false) end end,
      setNosAscentAim = function(v) ka.nosAscentAim = v and true or false v2.set("nosAscentAim", ka.nosAscentAim) syncNosAzureState() end,
      setNosAscentTarget = function(val)
        local s = (val == "Nearest to Nosferatu") and "Nearest to Nosferatu" or "Nearest to Impact"
        ka.nosAscentTarget = s
        v2.set("nosAscentTarget", s)
      end,
      setAzAutoQTE = function(v) ka.azAutoQTE = v and true or false v2.set("azAutoQTE", ka.azAutoQTE) syncNosAzureState() end,
      setAzQteDelay = function(n) ka.azQteDelay = math.clamp(tonumber(n) or 160, 40, 400) v2.set("azQteDelay", ka.azQteDelay) end,
      setAzGrabAim = function(v) ka.azGrabAim = v and true or false v2.set("azGrabAim", ka.azGrabAim) syncNosAzureState() end,
      setAzNoGrabStam = function(v) ka.azNoGrabStam = v and true or false v2.set("azNoGrabStam", ka.azNoGrabStam) syncNosAzureState() end,
      get = function(k) return ka[k] end,
      stop = ka.stopNosAzureSuite,
    })

    CFG_UI["NosAutoQTE"] = nosMainSec:AddToggle("NosAutoQTE", {
      Text = "Auto Bloodhook QTE",
      Default = ka.nosAutoQTE,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosAutoQTE(v) end)
      end,
    })
    CFG_UI["NosQteDelay"] = nosMainSec:AddSlider("NosQteDelay", {
      Text = "Bloodhook QTE Delay (ms)",
      Min = 20,
      Max = 350,
      Default = ka.nosQteDelay,
      Rounding = 0,
      Callback = function(n)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosQteDelay(n) end)
      end,
    })
    CFG_UI["NosBatsAim"] = nosMainSec:AddToggle("NosBatsAim", {
      Text = "Hunter's Feast Redirect Aim",
      Default = ka.nosBatsAim,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosBatsAim(v) end)
      end,
    })
    CFG_UI["NosSpireCtrl"] = nosMainSec:AddToggle("NosSpireCtrl", {
      Text = "Cataclysm Turn Control",
      Default = ka.nosSpireCtrl,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosSpireCtrl(v) end)
      end,
    })
    CFG_UI["NosSpireTurn"] = nosMainSec:AddSlider("NosSpireTurn", {
      Text = "Cataclysm Turn Speed",
      Min = 10,
      Max = 50,
      Default = ka.nosSpireTurn,
      Rounding = 0,
      Callback = function(n)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosSpireTurn(n) end)
      end,
    })
    CFG_UI["NosAscentCtrl"] = nosAscentSec:AddToggle("NosAscentCtrl", {
      Text = "Ascension & Dive Control",
      Default = ka.nosAscentCtrl,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosAscentCtrl(v) end)
      end,
    })
    CFG_UI["NosDiveTurn"] = nosAscentSec:AddSlider("NosDiveTurn", {
      Text = "Dive Bite Turn Speed",
      Min = 4,
      Max = 25,
      Default = ka.nosDiveTurn,
      Rounding = 0,
      Callback = function(n)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosDiveTurn(n) end)
      end,
    })
    CFG_UI["NosAscentAim"] = nosAscentSec:AddToggle("NosAscentAim", {
      Text = "Ascension Dive Aimbot",
      Default = ka.nosAscentAim,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosAscentAim(v) end)
      end,
    })
    CFG_UI["NosAscentTarget"] = nosAscentSec:AddDropdown("NosAscentTarget", {
      Text = "Dive Aim Target",
      Values = { "Nearest to Impact", "Nearest to Nosferatu" },
      Default = ka.nosAscentTarget,
      Multi = false,
      Callback = function(val)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setNosAscentTarget(val) end)
      end,
    })
    CFG_UI["AzAutoQTE"] = azSec:AddToggle("AzAutoQTE", {
      Text = "Auto Plant Defuse QTE",
      Default = ka.azAutoQTE,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setAzAutoQTE(v) end)
      end,
    })
    CFG_UI["AzQteDelay"] = azSec:AddSlider("AzQteDelay", {
      Text = "Plant QTE Step Delay (ms)",
      Min = 40,
      Max = 400,
      Default = ka.azQteDelay,
      Rounding = 0,
      Callback = function(n)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setAzQteDelay(n) end)
      end,
    })
    CFG_UI["AzGrabAim"] = azSec:AddToggle("AzGrabAim", {
      Text = "Enstrangle (Grab) Aimbot",
      Default = ka.azGrabAim,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setAzGrabAim(v) end)
      end,
    })
    CFG_UI["AzNoGrabStam"] = azSec:AddToggle("AzNoGrabStam", {
      Text = "No Grab Stamina Penalty",
      Default = ka.azNoGrabStam,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_NOS_AZ.setAzNoGrabStam(v) end)
      end,
    })

    task.defer(syncNosAzureState)
  end
end

-- [A752] Combat Extensions: Killer M1 Aimbot, Jane Doe Suite & Veeronica Suite
do
  local EXPERIMENTAL_ON = { JaneDoe = true, Veeronica = true }
  local ext = {
    killerM1Aim = v2.get("killerM1Aim", false) and true or false,
    jdInstantCrystal = EXPERIMENTAL_ON.JaneDoe and (v2.get("jdInstantCrystal", false) and true or false) or false,
    jdCrystalAim = EXPERIMENTAL_ON.JaneDoe and (v2.get("jdCrystalAim", false) and true or false) or false,
    jdHatchetAim = EXPERIMENTAL_ON.JaneDoe and (v2.get("jdHatchetAim", false) and true or false) or false,
    veeAutoTrick = EXPERIMENTAL_ON.Veeronica and (v2.get("veeAutoTrick", false) and true or false) or false,
    veeTrickStam = EXPERIMENTAL_ON.Veeronica and (v2.get("veeTrickStam", false) and true or false) or false,
    veeSk8Ctrl = EXPERIMENTAL_ON.Veeronica and (v2.get("veeSk8Ctrl", false) and true or false) or false,
    veeSk8Turn = math.clamp(tonumber(v2.get("veeSk8Turn", 5.0)) or 5.0, 1.0, 15.0),
    veeWallRebound = EXPERIMENTAL_ON.Veeronica and (v2.get("veeWallRebound", false) and true or false) or false,
    veeAutoPhase = EXPERIMENTAL_ON.Veeronica and (v2.get("veeAutoPhase", false) and true or false) or false,
    m1AimBound = false,
    m1AimUntil = 0,
    crystalCharging = false,
    crystalChargeStartAt = 0,
    crystalThrowUntil = 0,
    hatchetAimBound = false,
    hatchetAimUntil = 0,
    savedCrystalConfigs = setmetatable({}, { __mode = "k" }),
    savedVeeConfigs = setmetatable({}, { __mode = "k" }),
    killerM1Anims = {},
    killerM1Sounds = {},
    jdCrystalChargeAnims = { ["106527725058030"] = true },
    jdCrystalThrowAnims = { ["139929602101552"] = true },
    jdHatchetAnims = { ["111918351126361"] = true },
    veeSk8Anims = { ["123803922491274"] = true, ["117058860640843"] = true },
    veeWatchConn = nil,
    veeLastTrickAt = 0,
    veeWasSkating = false,
    veePhaseFiredThisSk8 = false,
    veePhasePending = false,
    veeLastPhaseAt = 0,
    veeLastSk8StartAt = 0,
    veePhaseSessionId = 0,
    sprintingMod = nil,
    netMod = nil,
    charConns = {},
    uiConns = {},
    mainCharConn = nil,
    actorsMod = nil,
    mouseMod = nil,
    origGetMousePos = nil,
    origGetCamCF = nil,
    hookedMouseMod = false,
    utilMod = nil,
    origUtilMousePos = nil,
    origUtilCamCF = nil,
    hookedUtilMod = false,
  }

  local M1_SKILL_BLACKLIST = {
    "corrupt", "pursuit", "override", "spike", "spire", "unravel", "sow",
    "blossom", "shockwave", "burrow", "unearth", "nova", "voidrush",
    "observant", "cry", "bloodhunt", "pizza", "digital", "footprint",
    "raging", "enragedstart", "enragedidle", "enragedwalk", "enragedrun",
  }

  local M1_NAME_WHITELIST = {
    "slash", "enragedslash", "stab", "attack", "behead", "bite",
    "swing", "golemslash", "punch", "chomp",
  }

  local function isLocalKiller(ch)
    ch = ch or localPlayer.Character
    return ch ~= nil and ch.Parent ~= nil and ch.Parent.Name == "Killers"
  end

  local function isLocalJaneDoe(ch)
    ch = ch or localPlayer.Character
    if not (ch and ch.Parent and ch.Parent.Name == "Survivors") then return false end
    return ch.Name == "JaneDoe" or ch:GetAttribute("CharacterName") == "JaneDoe"
  end

  local function isLocalVeeronica(ch)
    ch = ch or localPlayer.Character
    if not (ch and ch.Parent and ch.Parent.Name == "Survivors") then return false end
    return ch.Name == "Veeronica" or ch:GetAttribute("CharacterName") == "Veeronica"
  end

  local function isAnyVeeOn()
    return ext.veeAutoTrick or ext.veeTrickStam or ext.veeSk8Ctrl or ext.veeWallRebound or ext.veeAutoPhase
  end

  local function isAnyCombatExtOn()
    return ext.killerM1Aim or ext.jdInstantCrystal or ext.jdCrystalAim or ext.jdHatchetAim or isAnyVeeOn()
  end

  local function extractIdsToSet(val, outSet, depth)
    if (depth or 0) > 3 or val == nil then return end
    if type(val) == "string" or type(val) == "number" then
      local id = tostring(val):match("%d+")
      if id then outSet[id] = true end
    elseif typeof(val) == "Instance" then
      if val:IsA("Animation") then
        local id = tostring(val.AnimationId):match("%d+")
        if id then outSet[id] = true end
      elseif val:IsA("Sound") then
        local id = tostring(val.SoundId):match("%d+")
        if id then outSet[id] = true end
      end
    elseif type(val) == "table" then
      for _, v in pairs(val) do
        extractIdsToSet(v, outSet, (depth or 0) + 1)
      end
    end
  end

  local function harvestKillerM1Catalog(ch)
    table.clear(ext.killerM1Anims)
    table.clear(ext.killerM1Sounds)
    if not isLocalKiller(ch) then return end
    local kname = ch:GetAttribute("CharacterName") or ch.Name
    local skin = ch:GetAttribute("SkinName") or ""
    local base = tostring(kname):gsub("^[!#]", "")
    pcall(function()
      if a742oCollectAnimIds then
        local animList = a742oCollectAnimIds(kname, skin)
        if type(animList) == "table" then
          for _, aid in ipairs(animList) do
            ext.killerM1Anims[tostring(aid)] = true
          end
        end
      end
      if a655ScanM1 then
        local baseSnds = a655ScanM1(kname)
        if type(baseSnds) == "table" then
          for sid in pairs(baseSnds) do
            ext.killerM1Sounds[tostring(sid)] = true
          end
        end
      end
      if skin ~= "" and a655SkinM1 then
        local skinSnds = a655SkinM1(base, skin)
        if type(skinSnds) == "table" then
          for sid in pairs(skinSnds) do
            ext.killerM1Sounds[tostring(sid)] = true
          end
        end
      end
    end)
  end

  local CANONICAL_JD_CRYSTAL = {
    ChannelTime = 0.2,
    MinChargeTime = 0.25,
    MaxChargeTime = 2.0,
    MaximumHoldTime = 2.0,
    ChargeSpeedMult = 0.75,
  }

  local function patchSingleCrystalTable(crystalTbl, enable)
    if type(crystalTbl) ~= "table" then return end
    ext.savedCrystalConfigs[crystalTbl] = CANONICAL_JD_CRYSTAL
    if enable and __PLUS_GEN_ALIVE and not _G.__CS_KILLED then
      crystalTbl.ChannelTime = 0.15
      crystalTbl.MinChargeTime = 0.25
      crystalTbl.MaxChargeTime = 0.25
      crystalTbl.MaximumHoldTime = 999999
      crystalTbl.ChargeSpeedMult = 1
    else
      crystalTbl.ChannelTime = CANONICAL_JD_CRYSTAL.ChannelTime
      crystalTbl.MinChargeTime = CANONICAL_JD_CRYSTAL.MinChargeTime
      crystalTbl.MaxChargeTime = CANONICAL_JD_CRYSTAL.MaxChargeTime
      crystalTbl.MaximumHoldTime = CANONICAL_JD_CRYSTAL.MaximumHoldTime
      crystalTbl.ChargeSpeedMult = CANONICAL_JD_CRYSTAL.ChargeSpeedMult
    end
  end

  local jdCatalogHarvested = false
  local jdCrystalTables = setmetatable({}, { __mode = "k" })

  local function syncJaneDoeConfigs()
    local enable = ext.jdInstantCrystal and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
    pcall(function()
      if not jdCatalogHarvested then
        local assets = replicatedStorage:FindFirstChild("Assets")
        if assets then
          local function processJDConfigMod(cfgMod)
            if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
            local ok, cfg = pcall(require, cfgMod)
            if not (ok and type(cfg) == "table") then return end
            if type(cfg.Crystal) == "table" then
              jdCrystalTables[cfg.Crystal] = true
              patchSingleCrystalTable(cfg.Crystal, enable)
            end
            if type(cfg.Animations) == "table" then
              for k, v in pairs(cfg.Animations) do
                local kl = tostring(k):lower()
                if kl:find("crystal") and kl:find("charge") then
                  extractIdsToSet(v, ext.jdCrystalChargeAnims, 0)
                elseif kl:find("crystal") and kl:find("throw") then
                  extractIdsToSet(v, ext.jdCrystalThrowAnims, 0)
                elseif kl:find("axe") or kl:find("hatchet") then
                  extractIdsToSet(v, ext.jdHatchetAnims, 0)
                end
              end
            end
          end

          local surv = assets:FindFirstChild("Survivors")
          local jdBase = surv and surv:FindFirstChild("JaneDoe")
          if jdBase then processJDConfigMod(jdBase:FindFirstChild("Config")) end

          local skins = assets:FindFirstChild("Skins")
          local sSurv = skins and skins:FindFirstChild("Survivors")
          local jdSkins = sSurv and sSurv:FindFirstChild("JaneDoe")
          if jdSkins then
            for _, sk in ipairs(jdSkins:GetChildren()) do
              processJDConfigMod(sk:FindFirstChild("Config"))
            end
          end
          jdCatalogHarvested = true
        end
      else
        for cTbl in pairs(jdCrystalTables) do
          patchSingleCrystalTable(cTbl, enable)
        end
      end

      if not ext.actorsMod then
        local okA, aMod = pcall(function()
          return require(replicatedStorage.Modules.Gameplay.Actors)
        end)
        if okA and type(aMod) == "table" then ext.actorsMod = aMod end
      end
      local curActors = ext.actorsMod and ext.actorsMod.CurrentActors
      if type(curActors) == "table" then
        for _, act in pairs(curActors) do
          if type(act) == "table" and (act.Player == localPlayer or act.Rig == localPlayer.Character) then
            if type(act.Config) == "table" and type(act.Config.Crystal) == "table" then
              patchSingleCrystalTable(act.Config.Crystal, enable)
            end
            if enable and type(act.State) == "table" then
              act.State.CrystalFullChargeTime = nil
            end
          end
        end
      end

      for crystalTbl in pairs(ext.savedCrystalConfigs) do
        patchSingleCrystalTable(crystalTbl, enable)
      end
    end)
  end

  local CANONICAL_VEE_SK8 = {
    Sk8TurnControl = 0.65,
    Sk8PhaseBounceEnabled = false,
    Sk8TrickStamina = 10,
    Sk8TrickStaminaNerfed = 4,
  }

  local function patchSingleVeeConfig(cfgTbl, forceRestore)
    if type(cfgTbl) ~= "table" then return end
    local orig = ext.savedVeeConfigs[cfgTbl]
    if not orig then
      orig = {
        TurnControl = tonumber(cfgTbl.Sk8TurnControl) or CANONICAL_VEE_SK8.Sk8TurnControl,
        PhaseBounce = (cfgTbl.Sk8PhaseBounceEnabled == true),
        TrickStam = tonumber(cfgTbl.Sk8TrickStamina) or CANONICAL_VEE_SK8.Sk8TrickStamina,
        TrickStamNerfed = tonumber(cfgTbl.Sk8TrickStaminaNerfed) or CANONICAL_VEE_SK8.Sk8TrickStaminaNerfed,
      }
      ext.savedVeeConfigs[cfgTbl] = orig
    end
    local alive = (not forceRestore) and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
    if alive and ext.veeSk8Ctrl then
      cfgTbl.Sk8TurnControl = math.clamp(tonumber(ext.veeSk8Turn) or 5.0, 1.0, 15.0)
    else
      cfgTbl.Sk8TurnControl = orig.TurnControl
    end
    if alive and ext.veeWallRebound then
      cfgTbl.Sk8PhaseBounceEnabled = true
    else
      cfgTbl.Sk8PhaseBounceEnabled = orig.PhaseBounce
    end
    if alive and ext.veeTrickStam then
      cfgTbl.Sk8TrickStamina = orig.TrickStam
      cfgTbl.Sk8TrickStaminaNerfed = orig.TrickStam
    else
      cfgTbl.Sk8TrickStamina = orig.TrickStam
      cfgTbl.Sk8TrickStaminaNerfed = orig.TrickStamNerfed
    end
  end

  local veeCatalogHarvested = false
  local veeConfigTables = setmetatable({}, { __mode = "k" })

  local function syncVeeronicaConfigs(forceRestore)
    pcall(function()
      if not veeCatalogHarvested then
        local assets = replicatedStorage:FindFirstChild("Assets")
        if assets then
          local function processVeeConfigMod(cfgMod, isBase)
            if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
            local ok, cfg = pcall(require, cfgMod)
            if not (ok and type(cfg) == "table") then return end
            if isBase or cfg.Sk8TurnControl ~= nil or cfg.Sk8TrickStamina ~= nil or cfg.Sk8PhaseBounceEnabled ~= nil then
              veeConfigTables[cfg] = true
              patchSingleVeeConfig(cfg, forceRestore)
            end
            if type(cfg.Animations) == "table" then
              for k, v in pairs(cfg.Animations) do
                local kl = tostring(k):lower()
                if kl:find("sk8", 1, true) or kl:find("skate", 1, true) then
                  extractIdsToSet(v, ext.veeSk8Anims, 0)
                end
              end
            end
          end

          local surv = assets:FindFirstChild("Survivors")
          local veeBase = surv and surv:FindFirstChild("Veeronica")
          if veeBase then processVeeConfigMod(veeBase:FindFirstChild("Config"), true) end

          local skins = assets:FindFirstChild("Skins")
          local sSurv = skins and skins:FindFirstChild("Survivors")
          local veeSkins = sSurv and sSurv:FindFirstChild("Veeronica")
          if veeSkins then
            for _, sk in ipairs(veeSkins:GetChildren()) do
              processVeeConfigMod(sk:FindFirstChild("Config"), false)
            end
          end
          veeCatalogHarvested = true
        end
      else
        for cTbl in pairs(veeConfigTables) do
          patchSingleVeeConfig(cTbl, forceRestore)
        end
      end

      if not ext.actorsMod then
        local okA, aMod = pcall(function()
          return require(replicatedStorage.Modules.Gameplay.Actors)
        end)
        if okA and type(aMod) == "table" then ext.actorsMod = aMod end
      end
      local curActors = ext.actorsMod and ext.actorsMod.CurrentActors
      if type(curActors) == "table" then
        for _, act in pairs(curActors) do
          if type(act) == "table" and (act.Player == localPlayer or act.Rig == localPlayer.Character) and isLocalVeeronica(act.Rig or localPlayer.Character) then
            if type(act.Config) == "table" then
              patchSingleVeeConfig(act.Config, forceRestore)
            end
          end
        end
      end

      for cfgTbl in pairs(ext.savedVeeConfigs) do
        patchSingleVeeConfig(cfgTbl, forceRestore)
      end
    end)
  end

  local function findNearestLivingSurvivor(fromPos, maxDist)
    local pf = workspaceService:FindFirstChild("Players")
    local sf = pf and pf:FindFirstChild("Survivors")
    if not sf then return nil end
    local bestHrp, bestD = nil, maxDist or 15
    for _, surv in ipairs(sf:GetChildren()) do
      if surv:IsA("Model") and surv ~= localPlayer.Character and not surv:GetAttribute("Undetectable") then
        local sHrp = surv:FindFirstChild("HumanoidRootPart")
        local sHum = surv:FindFirstChildOfClass("Humanoid")
        if sHrp and sHum and sHum.Health > 0 then
          local d = (sHrp.Position - fromPos).Magnitude
          if d <= bestD then
            bestD = d
            bestHrp = sHrp
          end
        end
      end
    end
    return bestHrp
  end

  local function findNearestLivingKiller(fromPos, maxDist)
    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if not kf then return nil end
    local bestHrp, bestD = nil, maxDist or 180
    for _, k in ipairs(kf:GetChildren()) do
      if k:IsA("Model") and k ~= localPlayer.Character then
        local kHrp = k:FindFirstChild("HumanoidRootPart")
        local kHum = k:FindFirstChildOfClass("Humanoid")
        if kHrp and (not kHum or kHum.Health > 0) then
          local d = (kHrp.Position - fromPos).Magnitude
          if d <= bestD then
            bestD = d
            bestHrp = kHrp
          end
        end
      end
    end
    return bestHrp
  end

  local KILLER_M1_STEP = "CSKillerM1Aim"

  local function stopKillerM1Aim()
    local wasBound = ext.m1AimBound
    ext.m1AimBound = false
    ext.m1AimUntil = 0
    ext.m1LockedTarget = nil
    pcall(function() runService:UnbindFromRenderStep(KILLER_M1_STEP) end)
    if wasBound or a724RotLocks["killer_m1"] then
      pcall(function()
        local ch = localPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        a724RotUnlock(hum, "killer_m1")
      end)
    end
  end

  local function stepKillerM1Aim()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not ext.killerM1Aim or os.clock() > ext.m1AimUntil then
      stopKillerM1Aim()
      return
    end
    local ch = localPlayer.Character
    if not isLocalKiller(ch) then
      stopKillerM1Aim()
      return
    end
    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if not (myHrp and hum and hum.Health > 0) then
      stopKillerM1Aim()
      return
    end
    local targetHrp = nil
    local locked = ext.m1LockedTarget
    if locked and locked.Parent then
      local tModel = locked.Parent
      local tHum = tModel:FindFirstChildOfClass("Humanoid")
      if tModel.Parent and tModel.Parent.Name == "Survivors" and not tModel:GetAttribute("Undetectable") and tHum and tHum.Health > 0 and (locked.Position - myHrp.Position).Magnitude <= 16.5 then
        targetHrp = locked
      end
    end
    if not targetHrp then
      targetHrp = findNearestLivingSurvivor(myHrp.Position, 15)
      ext.m1LockedTarget = targetHrp
    end
    if not targetHrp then
      if a724RotLocks["killer_m1"] then
        a724RotUnlock(hum, "killer_m1")
      end
      return
    end
    local flat = Vector3.new(targetHrp.Position.X - myHrp.Position.X, 0, targetHrp.Position.Z - myHrp.Position.Z)
    if flat.Magnitude > 0.05 then
      a724RotLock(hum, "killer_m1")
      pcall(function() myHrp.AssemblyAngularVelocity = Vector3.zero end)
      myHrp.CFrame = CFrame.lookAt(myHrp.Position, Vector3.new(targetHrp.Position.X, myHrp.Position.Y, targetHrp.Position.Z))
    end
  end

  local function triggerKillerM1Aim()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not ext.killerM1Aim then return end
    local ch = localPlayer.Character
    if not isLocalKiller(ch) then return end
    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if not (myHrp and hum and hum.Health > 0) then return end
    if not ext.m1AimBound then
      ext.m1LockedTarget = nil
    end
    ext.m1AimUntil = os.clock() + 0.42
    stepKillerM1Aim()
    if not ext.m1AimBound and ext.m1AimUntil > os.clock() then
      ext.m1AimBound = true
      pcall(function()
        runService:UnbindFromRenderStep(KILLER_M1_STEP)
        runService:BindToRenderStep(KILLER_M1_STEP, Enum.RenderPriority.Character.Value + 2, stepKillerM1Aim)
      end)
    end
  end

  local PITCH_COMP_ANGLE = -math.atan(1 / 3)

  local function getChargeDisplayGui()
    local pg = localPlayer:FindFirstChild("PlayerGui")
    local tempUi = pg and pg:FindFirstChild("TemporaryUI")
    local cd = tempUi and tempUi:FindFirstChild("ChargeDisplay")
    if cd and cd.Parent then
      if cd:IsA("GuiObject") and not cd.Visible then return nil end
      return cd
    end
    return nil
  end

  local function getMyJaneDoeActor()
    if not ext.actorsMod then
      local okA, aMod = pcall(function()
        return require(replicatedStorage.Modules.Gameplay.Actors)
      end)
      if okA and type(aMod) == "table" then ext.actorsMod = aMod end
    end
    local curActors = ext.actorsMod and ext.actorsMod.CurrentActors
    if type(curActors) ~= "table" then return nil end
    local myAct = curActors[localPlayer]
    if type(myAct) == "table" then return myAct end
    for _, act in pairs(curActors) do
      if type(act) == "table" and (act.Player == localPlayer or act.Rig == localPlayer.Character) then
        return act
      end
    end
    return nil
  end

  local function isCrystalAimActiveNow()
    local now = os.clock()
    if ext.crystalCharging and (now - ext.crystalChargeStartAt) > 12 then
      ext.crystalCharging = false
    end
    if ext.crystalCharging or now <= ext.crystalThrowUntil then
      return true
    end
    if getChargeDisplayGui() ~= nil then
      if not ext.crystalCharging then
        ext.crystalCharging = true
        ext.crystalChargeStartAt = now
      end
      return true
    end
    local act = getMyJaneDoeActor()
    local st = act and act.State
    if type(st) == "table" and st.IsCrystalEquipped == true then
      return true
    end
    return false
  end

  local function computeCrystalBallisticAimPos()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ext.jdCrystalAim) then
      return nil, nil, nil
    end
    local ch = localPlayer.Character
    if not isLocalJaneDoe(ch) then
      return nil, nil, nil
    end
    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if not (myHrp and hum and hum.Health > 0) then
      return nil, nil, nil
    end
    if not isCrystalAimActiveNow() then
      return nil, nil, nil
    end
    local kHrp = findNearestLivingKiller(myHrp.Position, 180)
    if not kHrp then
      return nil, nil, nil
    end

    local act = getMyJaneDoeActor()
    local cCfg = act and type(act.Config) == "table" and act.Config.Crystal
    local minSpd = (type(cCfg) == "table" and tonumber(cCfg.MinSpeed)) or 35
    local maxSpd = (type(cCfg) == "table" and tonumber(cCfg.MaxSpeed)) or 250
    local gravArc = (type(cCfg) == "table" and tonumber(cCfg.ProjectileArc)) or 40
    local maxChargeT = (type(cCfg) == "table" and tonumber(cCfg.MaxChargeTime)) or 2.0
    local chanT = (type(cCfg) == "table" and tonumber(cCfg.ChannelTime)) or 0.2

    local chargeRatio = 1.0
    if not ext.jdInstantCrystal and maxChargeT > 0.05 then
      local elapsed = math.max(0, os.clock() - (ext.crystalChargeStartAt or os.clock()) - chanT)
      chargeRatio = math.clamp(elapsed / maxChargeT, 0.125, 1.0)
    end
    local projSpd = minSpd + (maxSpd - minSpd) * chargeRatio
    local liftY = (hum.HipHeight + (myHrp.Size.Y * 0.5)) * 0.5
    local launchOrigin = myHrp.Position + Vector3.new(0, liftY, 0)

    local kPos = kHrp.Position
    local kVel = kHrp.AssemblyLinearVelocity
    local flatVel = Vector3.new(kVel.X, 0, kVel.Z)
    if flatVel.Magnitude > 85 then
      flatVel = flatVel.Unit * 85
    end
    local dist0 = (kPos - launchOrigin).Magnitude
    local tFlight = math.clamp(dist0 / math.max(projSpd, 35), 0.02, 2.2)
    local predPos = kPos + flatVel * tFlight
    tFlight = math.clamp((predPos - launchOrigin).Magnitude / math.max(projSpd, 35), 0.02, 2.2)
    predPos = kPos + flatVel * tFlight
    local gravDrop = 0.5 * gravArc * (tFlight * tFlight)
    local aimPoint = predPos + Vector3.new(0, gravDrop, 0)
    return aimPoint, launchOrigin, myHrp
  end

  local function buildCompensatedCamCF(aimPoint, myHrp, fallbackCF)
    local cam = workspaceService.CurrentCamera
    local camPos = (cam and cam.CFrame.Position)
      or (typeof(fallbackCF) == "CFrame" and fallbackCF.Position)
      or myHrp.Position
    local delta = aimPoint - myHrp.Position
    if delta.Magnitude < 0.05 then
      return fallbackCF or (cam and cam.CFrame) or myHrp.CFrame
    end
    local dirToAim = delta.Unit
    return CFrame.lookAt(camPos, camPos + dirToAim) * CFrame.Angles(PITCH_COMP_ANGLE, 0, 0)
  end

  local function restoreCrystalSilentAimHooks()
    if ext.hookedMouseMod and ext.mouseMod then
      pcall(function()
        if ext.origGetMousePos then ext.mouseMod.GetMousePos = ext.origGetMousePos end
        if ext.origGetCamCF then ext.mouseMod.GetCameraCFrame = ext.origGetCamCF end
      end)
      ext.hookedMouseMod = false
    end
    if ext.hookedUtilMod and ext.utilMod then
      pcall(function()
        if ext.origUtilMousePos then ext.utilMod.GetPlayerMousePosition = ext.origUtilMousePos end
        if ext.origUtilCamCF then ext.utilMod.GetPlayerCameraCFrame = ext.origUtilCamCF end
      end)
      ext.hookedUtilMod = false
    end
  end

  local function syncCrystalSilentAimHooks()
    local want = ext.jdCrystalAim and __PLUS_GEN_ALIVE and not _G.__CS_KILLED
    if not want then
      restoreCrystalSilentAimHooks()
      return
    end
    pcall(function()
      if not ext.mouseMod then
        local sys = replicatedStorage:FindFirstChild("Systems")
        local ply = sys and sys:FindFirstChild("Player")
        local misc = ply and ply:FindFirstChild("Miscellaneous")
        local mpMod = misc and misc:FindFirstChild("GetPlayerMousePosition")
        if mpMod and mpMod:IsA("ModuleScript") then
          local okM, mTbl = pcall(require, mpMod)
          if okM and type(mTbl) == "table" then ext.mouseMod = mTbl end
        end
      end
      local mMod = ext.mouseMod
      if type(mMod) == "table" and not ext.hookedMouseMod then
        if type(mMod.GetMousePos) == "function" then
          ext.origGetMousePos = ext.origGetMousePos or mMod.GetMousePos
          mMod.GetMousePos = function(...)
            local aimPoint = computeCrystalBallisticAimPos()
            if aimPoint then
              return aimPoint
            end
            return ext.origGetMousePos(...)
          end
        end
        if type(mMod.GetCameraCFrame) == "function" then
          ext.origGetCamCF = ext.origGetCamCF or mMod.GetCameraCFrame
          mMod.GetCameraCFrame = function(...)
            local origCF = ext.origGetCamCF(...)
            local aimPoint, _, myHrp = computeCrystalBallisticAimPos()
            if aimPoint and myHrp then
              return buildCompensatedCamCF(aimPoint, myHrp, origCF)
            end
            return origCF
          end
        end
        ext.hookedMouseMod = true
      end
    end)

    pcall(function()
      if not ext.utilMod then
        local mods = replicatedStorage:FindFirstChild("Modules")
        local utils = mods and mods:FindFirstChild("Utilities")
        local uMod = utils and utils:FindFirstChild("Util")
        if uMod and uMod:IsA("ModuleScript") then
          local okU, uTbl = pcall(require, uMod)
          if okU and type(uTbl) == "table" then ext.utilMod = uTbl end
        end
      end
      local uMod = ext.utilMod
      if type(uMod) == "table" and not ext.hookedUtilMod then
        if type(uMod.GetPlayerMousePosition) == "function" then
          ext.origUtilMousePos = ext.origUtilMousePos or uMod.GetPlayerMousePosition
          uMod.GetPlayerMousePosition = function(selfArg, plrArg, ...)
            local targetPlr = (plrArg == nil and typeof(selfArg) == "Instance") and selfArg or plrArg
            if targetPlr == nil or targetPlr == localPlayer then
              local aimPoint = computeCrystalBallisticAimPos()
              if aimPoint then
                return aimPoint
              end
            end
            return ext.origUtilMousePos(selfArg, plrArg, ...)
          end
        end
        if type(uMod.GetPlayerCameraCFrame) == "function" then
          ext.origUtilCamCF = ext.origUtilCamCF or uMod.GetPlayerCameraCFrame
          uMod.GetPlayerCameraCFrame = function(selfArg, plrArg, ...)
            local origCF = ext.origUtilCamCF(selfArg, plrArg, ...)
            local targetPlr = (plrArg == nil and typeof(selfArg) == "Instance") and selfArg or plrArg
            if targetPlr == nil or targetPlr == localPlayer then
              local aimPoint, _, myHrp = computeCrystalBallisticAimPos()
              if aimPoint and myHrp then
                return buildCompensatedCamCF(aimPoint, myHrp, origCF)
              end
            end
            return origCF
          end
        end
        ext.hookedUtilMod = true
      end
    end)
  end

  local function stopCrystalAim()
    ext.crystalCharging = false
    ext.crystalThrowUntil = 0
  end

  local function startCrystalAimWindow(isThrowPhase)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not ext.jdCrystalAim then return end
    local ch = localPlayer.Character
    if not isLocalJaneDoe(ch) then return end
    local now = os.clock()
    if isThrowPhase then
      ext.crystalCharging = false
      ext.crystalThrowUntil = now + 0.85
    else
      if not ext.crystalCharging then
        ext.crystalChargeStartAt = now
      end
      ext.crystalCharging = true
    end
  end

  local JD_HATCHET_STEP = "CSJDHatchetAim"

  local function stopHatchetAim()
    local wasBound = ext.hatchetAimBound
    ext.hatchetAimBound = false
    ext.hatchetAimUntil = 0
    pcall(function() runService:UnbindFromRenderStep(JD_HATCHET_STEP) end)
    if wasBound or a724RotLocks["jd_hatchet"] then
      pcall(function()
        local ch = localPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        a724RotUnlock(hum, "jd_hatchet")
      end)
    end
  end

  local function stepHatchetAim()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not ext.jdHatchetAim or os.clock() > ext.hatchetAimUntil then
      stopHatchetAim()
      return
    end
    local ch = localPlayer.Character
    if not isLocalJaneDoe(ch) then
      stopHatchetAim()
      return
    end
    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if not (myHrp and hum and hum.Health > 0) then
      stopHatchetAim()
      return
    end
    local kHrp = findNearestLivingKiller(myHrp.Position, 28)
    if not kHrp then
      if a724RotLocks["jd_hatchet"] then
        a724RotUnlock(hum, "jd_hatchet")
      end
      return
    end
    local dist = (kHrp.Position - myHrp.Position).Magnitude
    local kVel = kHrp.AssemblyLinearVelocity
    local flatVel = Vector3.new(kVel.X, 0, kVel.Z)
    local leadT = math.clamp(dist / 45, 0.04, 0.22)
    local aimPos = kHrp.Position + flatVel * leadT
    local flat = Vector3.new(aimPos.X - myHrp.Position.X, 0, aimPos.Z - myHrp.Position.Z)
    if flat.Magnitude > 0.05 then
      a724RotLock(hum, "jd_hatchet")
      pcall(function() myHrp.AssemblyAngularVelocity = Vector3.zero end)
      myHrp.CFrame = CFrame.lookAt(myHrp.Position, Vector3.new(aimPos.X, myHrp.Position.Y, aimPos.Z))
    end
  end

  local function startHatchetAimWindow()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not ext.jdHatchetAim then return end
    local ch = localPlayer.Character
    if not isLocalJaneDoe(ch) then return end
    local myHrp = ch:FindFirstChild("HumanoidRootPart")
    local hum = ch:FindFirstChildOfClass("Humanoid")
    if not (myHrp and hum and hum.Health > 0) then return end
    ext.hatchetAimUntil = os.clock() + 1.0
    stepHatchetAim()
    if not ext.hatchetAimBound and ext.hatchetAimUntil > os.clock() then
      ext.hatchetAimBound = true
      pcall(function()
        runService:UnbindFromRenderStep(JD_HATCHET_STEP)
        runService:BindToRenderStep(JD_HATCHET_STEP, Enum.RenderPriority.Character.Value + 3, stepHatchetAim)
      end)
    end
  end

  local extCharSeq = 0

  local function clearExtCharConns()
    extCharSeq += 1
    for i = #ext.charConns, 1, -1 do
      local c = ext.charConns[i]
      ext.charConns[i] = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local hookedCdInsts = setmetatable({}, { __mode = "k" })

  local function clearExtUiConns()
    table.clear(hookedCdInsts)
    for i = #ext.uiConns, 1, -1 do
      local c = ext.uiConns[i]
      ext.uiConns[i] = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local function isKillerM1Anim(animId, animName)
    if animId and (ext.killerM1Anims[animId] or (A742o_ANIM and A742o_ANIM[animId])) then
      return true
    end
    if not animName or animName == "" then return false end
    for _, bad in ipairs(M1_SKILL_BLACKLIST) do
      if animName:find(bad, 1, true) then
        return false
      end
    end
    for _, good in ipairs(M1_NAME_WHITELIST) do
      if animName:find(good, 1, true) then
        return true
      end
    end
    return false
  end

  local function ensureUtilMod()
    if ext.utilMod then return ext.utilMod end
    pcall(function()
      local mods = replicatedStorage:FindFirstChild("Modules")
      local utils = mods and mods:FindFirstChild("Utilities")
      local uMod = utils and utils:FindFirstChild("Util")
      if uMod and uMod:IsA("ModuleScript") then
        local okU, uTbl = pcall(require, uMod)
        if okU and type(uTbl) == "table" then ext.utilMod = uTbl end
      end
    end)
    return ext.utilMod
  end

  local function forceUnstuckJaneDoeCrystal()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
    local ch = localPlayer.Character
    if not isLocalJaneDoe(ch) then return end
    if getChargeDisplayGui() ~= nil then return end
    local act = getMyJaneDoeActor()
    local st = act and act.State
    if type(st) ~= "table" or st.IsCrystalEquipped ~= true then return end

    st.IsCrystalEquipped = false
    st.CrystalFullChargeTime = nil

    pcall(function()
      local anims = act.Animations
      if type(anims) == "table" and anims.CrystalThrowCharge and type(anims.CrystalThrowCharge.Stop) == "function" then
        anims.CrystalThrowCharge:Stop(0.1)
      end
    end)

    pcall(function()
      local hum = ch:FindFirstChildOfClass("Humanoid")
      local an = hum and hum:FindFirstChildOfClass("Animator")
      if an then
        for _, tr in ipairs(an:GetPlayingAnimationTracks()) do
          local aid = tr.Animation and tostring(tr.Animation.AnimationId):match("%d+")
          local aName = ((tr.Animation and tr.Animation.Name) or tr.Name or ""):lower()
          if (aid and ext.jdCrystalChargeAnims[aid]) or (aName:find("crystal", 1, true) and aName:find("charge", 1, true)) then
            tr:Stop(0.1)
          end
        end
      end
    end)

    pcall(function()
      local uMod = ensureUtilMod()
      if type(uMod) == "table" and type(uMod.ToggleLockForAbilityIcon) == "function" then
        uMod:ToggleLockForAbilityIcon("Axe", "JaneDoeCrystalEquipped", false)
      end
    end)

    pcall(function()
      local beh = act.Behavior
      if type(beh) == "table" and type(beh.lcl_OnCrystalUnequipped) == "function" then
        beh:lcl_OnCrystalUnequipped(act)
      end
    end)
  end

  local function bindChargeDisplayWatchers()
    clearExtUiConns()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and (ext.jdInstantCrystal or ext.jdCrystalAim)) then return end
    local pg = localPlayer:FindFirstChild("PlayerGui")
    if not pg then return end
    local function onChargeDisplayAdded(inst)
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
      if inst and inst.Name == "ChargeDisplay" and inst.Parent and inst.Parent.Name == "TemporaryUI" then
        if ext.jdInstantCrystal then
          syncJaneDoeConfigs()
        end
        if ext.jdCrystalAim then
          startCrystalAimWindow(false)
        end
        if not hookedCdInsts[inst] then
          local ancConn
          ancConn = inst.AncestryChanged:Connect(function(_, parent)
            if not parent then
              ext.crystalCharging = false
              if ext.jdCrystalAim then
                ext.crystalThrowUntil = math.max(ext.crystalThrowUntil, os.clock() + 0.85)
              end
              task.delay(0.38, forceUnstuckJaneDoeCrystal)
              hookedCdInsts[inst] = nil
              if ancConn then
                local c0 = ancConn
                ancConn = nil
                pcall(function() c0:Disconnect() end)
                local idx = table.find(ext.uiConns, c0)
                if idx then table.remove(ext.uiConns, idx) end
              end
            end
          end)
          hookedCdInsts[inst] = ancConn
          ext.uiConns[#ext.uiConns + 1] = ancConn
        end
      end
    end
    local hookedTempUi = nil
    local function bindTempUiFolder(tempUi)
      if not (tempUi and tempUi.Parent == pg) or hookedTempUi == tempUi then return end
      hookedTempUi = tempUi
      ext.uiConns[#ext.uiConns + 1] = tempUi.ChildAdded:Connect(onChargeDisplayAdded)
      local curCd = getChargeDisplayGui()
      if curCd then
        onChargeDisplayAdded(curCd)
      end
    end
    local tempUi0 = pg:FindFirstChild("TemporaryUI")
    if tempUi0 then
      bindTempUiFolder(tempUi0)
    end
    ext.uiConns[#ext.uiConns + 1] = pg.ChildAdded:Connect(function(child)
      if child.Name == "TemporaryUI" then
        task.defer(bindTempUiFolder, child)
      end
    end)
  end

  local vimService = nil
  pcall(function() vimService = game:GetService("VirtualInputManager") end)

  local function fireVeeTrickInput()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ext.veeAutoTrick) then return end
    local pressedBtn = nil
    if type(firesignal) == "function" then
      pcall(function()
        if not ext.sprintingMod then
          local okS, sMod = pcall(function()
            return require(replicatedStorage.Systems.Character.Game.Sprinting)
          end)
          if okS and type(sMod) == "table" then ext.sprintingMod = sMod end
        end
        local mb = ext.sprintingMod and rawget(ext.sprintingMod, "MobileButton")
        if typeof(mb) == "Instance" and mb:IsA("GuiButton") and mb.Visible then
          pressedBtn = mb
          if mb.MouseButton1Down then firesignal(mb.MouseButton1Down) end
        end
      end)
    end
    if vimService then
      pcall(function()
        vimService:SendKeyEvent(true, Enum.KeyCode.Space, false, game)
      end)
    end
    task.delay(0.04, function()
      if pressedBtn and type(firesignal) == "function" then
        pcall(function()
          if pressedBtn.MouseButton1Up then firesignal(pressedBtn.MouseButton1Up) end
        end)
      end
      if vimService then
        pcall(function()
          vimService:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
        end)
      end
    end)
  end

  local function findNearestLivingKillerModel(fromPos)
    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if not kf then return nil end
    local bestModel, bestD = nil, math.huge
    for _, k in ipairs(kf:GetChildren()) do
      if k:IsA("Model") and k ~= localPlayer.Character then
        local kHrp = k:FindFirstChild("HumanoidRootPart")
        local kHum = k:FindFirstChildOfClass("Humanoid")
        if kHrp and kHum and kHum.Health > 0 then
          local d = fromPos and (kHrp.Position - fromPos).Magnitude or 0
          if d < bestD then
            bestD = d
            bestModel = k
          end
        end
      end
    end
    return bestModel
  end

  local function scheduleVeeAutoPhase(sessionId)
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ext.veeAutoPhase) then return end
    if ext.veePhaseFiredThisSk8 or ext.veePhasePending then return end
    local now0 = os.clock()
    if now0 - (ext.veeLastPhaseAt or 0) < 1.0 then return end
    ext.veePhasePending = true
    task.delay(0.12, function()
      ext.veePhasePending = false
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ext.veeAutoPhase) then return end
      if ext.veePhaseFiredThisSk8 or ext.veePhaseSessionId ~= sessionId then return end
      local ch = localPlayer.Character
      if not isLocalVeeronica(ch) then return end
      local act = getMyJaneDoeActor()
      local st = act and type(act.State) == "table" and act.State or nil
      for _ = 1, 4 do
        if st and st.isSkating == true then break end
        task.wait(0.06)
        if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and ext.veeAutoPhase) then return end
        if ext.veePhaseFiredThisSk8 or ext.veePhaseSessionId ~= sessionId then return end
        act = getMyJaneDoeActor()
        st = act and type(act.State) == "table" and act.State or nil
      end
      if not (st and st.isSkating == true) then return end
      local meta = type(act.Meta) == "table" and act.Meta or nil
      local curChan = (meta and tonumber(meta.CurrentChannel)) or 1
      local uses = (meta and tonumber(meta.Sk8AbilityUses)) or 0
      if curChan ~= 1 or uses >= 1 then return end
      local myHrp = ch:FindFirstChild("HumanoidRootPart")
      local killerModel = findNearestLivingKillerModel(myHrp and myHrp.Position)
      if not killerModel then return end
      if not ext.netMod then
        pcall(function()
          ext.netMod = require(replicatedStorage.Modules.Network.Network)
        end)
      end
      if type(ext.netMod) == "table" and type(ext.netMod.FireServerConnection) == "function" then
        ext.veePhaseFiredThisSk8 = true
        ext.veeLastPhaseAt = os.clock()
        if meta then
          meta.Sk8AbilityUses = uses + 1
        end
        pcall(function()
          ext.netMod:FireServerConnection(localPlayer.Name .. "SkatePhase", "REMOTE_EVENT", killerModel)
        end)
      end
    end)
  end

  local function onVeeSk8Started()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
    local now = os.clock()
    if now - (ext.veeLastSk8StartAt or 0) < 0.85 then return end
    ext.veeLastSk8StartAt = now
    ext.veePhaseSessionId += 1
    ext.veePhaseFiredThisSk8 = false
    if ext.veeAutoPhase then
      scheduleVeeAutoPhase(ext.veePhaseSessionId)
    end
  end

  local function stopVeeWatcher()
    if ext.veeWatchConn then
      local c = ext.veeWatchConn
      ext.veeWatchConn = nil
      pcall(function() c:Disconnect() end)
    end
    ext.veeWasSkating = false
    ext.veePhaseFiredThisSk8 = false
    ext.veePhasePending = false
    ext.veeLastSk8StartAt = 0
  end

  local function stepVeeSk8Watcher()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and (ext.veeAutoTrick or ext.veeAutoPhase)) then
      stopVeeWatcher()
      return
    end
    local ch = localPlayer.Character
    if not isLocalVeeronica(ch) then
      ext.veeWasSkating = false
      ext.veePhaseFiredThisSk8 = false
      ext.veePhasePending = false
      return
    end
    local act = getMyJaneDoeActor()
    if not act then return end
    if (ext.veeSk8Ctrl or ext.veeWallRebound or ext.veeTrickStam) and type(act.Config) == "table" and not ext.savedVeeConfigs[act.Config] then
      patchSingleVeeConfig(act.Config, false)
    end
    local st = type(act.State) == "table" and act.State or nil
    local skatingNow = (st and st.isSkating == true) == true
    if skatingNow and not ext.veeWasSkating then
      ext.veeWasSkating = true
      onVeeSk8Started()
    elseif not skatingNow and ext.veeWasSkating then
      ext.veeWasSkating = false
      ext.veePhaseFiredThisSk8 = false
      ext.veePhasePending = false
      ext.veeLastSk8StartAt = 0
    end

    if ext.veeAutoTrick and skatingNow then
      local insts = type(act.Instances) == "table" and act.Instances or nil
      local hl = (insts and insts.Sk8Highlight) or ch:FindFirstChild("Sk8Highlight")
      if hl and hl:IsA("Highlight") and hl.Adornee == (act.Rig or ch) then
        local now = os.clock()
        if now - (ext.veeLastTrickAt or 0) >= 0.30 then
          ext.veeLastTrickAt = now
          fireVeeTrickInput()
        end
      end
    end
  end

  local function syncVeeWatcher()
    local want = __PLUS_GEN_ALIVE and not _G.__CS_KILLED and (ext.veeAutoTrick or ext.veeAutoPhase) and isLocalVeeronica(localPlayer.Character)
    if want then
      if not ext.veeWatchConn then
        ext.veeWatchConn = runService.Heartbeat:Connect(stepVeeSk8Watcher)
      end
    else
      stopVeeWatcher()
    end
  end

  local function hookLocalCombatCharacter(ch)
    clearExtCharConns()
    ext.hookedChar = nil
    ext.killerSoundsHooked = false
    stopKillerM1Aim()
    stopCrystalAim()
    stopHatchetAim()
    stopVeeWatcher()
    if not (ch and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
    if not isAnyCombatExtOn() then return end

    ext.hookedChar = ch
    local mySeq = extCharSeq
    task.spawn(function()
      local hum = ch:FindFirstChildOfClass("Humanoid") or ch:WaitForChild("Humanoid", 5)
      local animator = hum and (hum:FindFirstChildOfClass("Animator") or hum:WaitForChild("Animator", 5))
      if extCharSeq ~= mySeq or not (ch.Parent and localPlayer.Character == ch and __PLUS_GEN_ALIVE and not _G.__CS_KILLED) then
        return
      end

      harvestKillerM1Catalog(ch)
      syncJaneDoeConfigs()
      syncVeeronicaConfigs(false)
      syncVeeWatcher()

      local localSndConns = {}
      ext.charConns[#ext.charConns + 1] = {
        Disconnect = function()
          for s, dropFn in pairs(localSndConns) do
            localSndConns[s] = nil
            pcall(dropFn)
          end
        end,
      }
      local function checkLocalM1Sound(snd)
        if not (ext.killerM1Aim and isLocalKiller(ch) and snd and snd.Parent) then return end
        local sid = tostring(snd.SoundId):match("%d+")
        if sid and (ext.killerM1Sounds[sid] or (A655_SWING and A655_SWING[sid])) then
          triggerKillerM1Aim()
        end
      end
      local function bindLocalSound(d)
        if not (d and d:IsA("Sound") and d.Parent) or localSndConns[d] then return end
        local cPlay, cPlaying, cId, cAnc
        local function dropLocalSnd()
          localSndConns[d] = nil
          if cPlay then pcall(function() cPlay:Disconnect() end) cPlay = nil end
          if cPlaying then pcall(function() cPlaying:Disconnect() end) cPlaying = nil end
          if cId then pcall(function() cId:Disconnect() end) cId = nil end
          if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
        end
        localSndConns[d] = dropLocalSnd
        cPlay = d.Played:Connect(function()
          checkLocalM1Sound(d)
        end)
        cPlaying = d:GetPropertyChangedSignal("IsPlaying"):Connect(function()
          if d.IsPlaying then checkLocalM1Sound(d) end
        end)
        cId = d:GetPropertyChangedSignal("SoundId"):Connect(function()
          if d.IsPlaying then checkLocalM1Sound(d) end
        end)
        cAnc = d.AncestryChanged:Connect(function(_, parent)
          if not parent then dropLocalSnd() end
        end)
        if d.IsPlaying then checkLocalM1Sound(d) end
      end

      local killerSoundsHooked = false
      local function bindKillerSoundHooksIfNeeded()
        if killerSoundsHooked or extCharSeq ~= mySeq then return end
        if not (ext.killerM1Aim and isLocalKiller(ch)) then return end
        killerSoundsHooked = true
        ext.killerSoundsHooked = true
        for _, d in ipairs(ch:GetDescendants()) do
          if d:IsA("Sound") then bindLocalSound(d) end
        end
        ext.charConns[#ext.charConns + 1] = ch.DescendantAdded:Connect(function(d)
          if extCharSeq ~= mySeq then return end
          if d:IsA("Sound") then
            task.defer(bindLocalSound, d)
          end
        end)
      end

      ext.charConns[#ext.charConns + 1] = ch.AncestryChanged:Connect(function()
        if extCharSeq ~= mySeq or not ch.Parent then return end
        harvestKillerM1Catalog(ch)
        syncJaneDoeConfigs()
        syncVeeronicaConfigs(false)
        syncVeeWatcher()
        bindKillerSoundHooksIfNeeded()
      end)
      ext.charConns[#ext.charConns + 1] = ch:GetAttributeChangedSignal("SkinName"):Connect(function()
        if extCharSeq ~= mySeq then return end
        harvestKillerM1Catalog(ch)
        syncJaneDoeConfigs()
        syncVeeronicaConfigs(false)
      end)
      ext.charConns[#ext.charConns + 1] = ch:GetAttributeChangedSignal("CharacterName"):Connect(function()
        if extCharSeq ~= mySeq then return end
        harvestKillerM1Catalog(ch)
        syncJaneDoeConfigs()
        syncVeeronicaConfigs(false)
        syncVeeWatcher()
        bindKillerSoundHooksIfNeeded()
      end)

      bindKillerSoundHooksIfNeeded()

      if animator then
        ext.charConns[#ext.charConns + 1] = animator.AnimationPlayed:Connect(function(track)
          if extCharSeq ~= mySeq or not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED) then return end
          local anim = track and track.Animation
          local animId = anim and tostring(anim.AnimationId):match("%d+")
          local animName = ((anim and anim.Name) or (track and track.Name) or ""):lower()

          if ext.killerM1Aim and isLocalKiller(ch) then
            if isKillerM1Anim(animId, animName) then
              triggerKillerM1Aim()
            end
          end

          if isLocalJaneDoe(ch) then
            local isCharge = (animId and ext.jdCrystalChargeAnims[animId]) or (animName:find("crystal", 1, true) ~= nil and animName:find("charge", 1, true) ~= nil)
            local isThrow = (animId and ext.jdCrystalThrowAnims[animId]) or (animName:find("crystal", 1, true) ~= nil and animName:find("throw", 1, true) ~= nil and not isCharge)
            local isAxe = (animId and ext.jdHatchetAnims[animId]) or animName:find("axe", 1, true) ~= nil or animName:find("hatchet", 1, true) ~= nil

            if isCharge then
              if ext.jdInstantCrystal then
                syncJaneDoeConfigs()
              end
              if ext.jdCrystalAim then
                startCrystalAimWindow(false)
              end
              pcall(function()
                track.Stopped:Once(function()
                  ext.crystalCharging = false
                  if ext.jdCrystalAim then
                    ext.crystalThrowUntil = math.max(ext.crystalThrowUntil, os.clock() + 0.85)
                  end
                  task.delay(0.38, forceUnstuckJaneDoeCrystal)
                end)
              end)
            elseif isThrow then
              if ext.jdCrystalAim then
                startCrystalAimWindow(true)
              end
            elseif isAxe then
              if ext.jdHatchetAim then
                startHatchetAimWindow()
              end
            end
          end

          if isLocalVeeronica(ch) then
            local isSk8Anim = (animId and ext.veeSk8Anims[animId]) or animName:find("sk8", 1, true) ~= nil or animName:find("skate", 1, true) ~= nil
            if isSk8Anim then
              if ext.veeSk8Ctrl or ext.veeWallRebound or ext.veeTrickStam then
                syncVeeronicaConfigs(false)
              end
              onVeeSk8Started()
            end
          end
        end)
      end
    end)
  end

  local function syncCombatExtState()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
    syncJaneDoeConfigs()
    syncVeeronicaConfigs(false)
    syncCrystalSilentAimHooks()
    syncVeeWatcher()
    if not ext.killerM1Aim then stopKillerM1Aim() end
    if not ext.jdCrystalAim then stopCrystalAim() end
    if not ext.jdHatchetAim then stopHatchetAim() end
    bindChargeDisplayWatchers()
    if isAnyCombatExtOn() then
      if not ext.mainCharConn then
        ext.mainCharConn = localPlayer.CharacterAdded:Connect(function(ch)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
          clearExtCharConns()
          ext.hookedChar = nil
          ext.killerSoundsHooked = false
          stopKillerM1Aim()
          stopCrystalAim()
          stopHatchetAim()
          stopVeeWatcher()
          task.delay(0.5, function()
            if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and localPlayer.Character == ch then
              hookLocalCombatCharacter(ch)
            end
          end)
        end)
      end
      local curCh = localPlayer.Character
      if curCh and (#ext.charConns == 0 or ext.hookedChar ~= curCh or (ext.killerM1Aim and isLocalKiller(curCh) and not ext.killerSoundsHooked)) then
        hookLocalCombatCharacter(curCh)
      end
    else
      clearExtCharConns()
      ext.hookedChar = nil
      ext.killerSoundsHooked = false
      stopVeeWatcher()
      if ext.mainCharConn then
        pcall(function() ext.mainCharConn:Disconnect() end)
        ext.mainCharConn = nil
      end
    end
  end

  local function stopCombatExt()
    ext.killerM1Aim = false
    ext.jdInstantCrystal = false
    ext.jdCrystalAim = false
    ext.jdHatchetAim = false
    ext.veeAutoTrick = false
    ext.veeTrickStam = false
    ext.veeSk8Ctrl = false
    ext.veeWallRebound = false
    ext.veeAutoPhase = false
    syncJaneDoeConfigs()
    syncVeeronicaConfigs(true)
    stopVeeWatcher()
    restoreCrystalSilentAimHooks()
    stopKillerM1Aim()
    stopCrystalAim()
    stopHatchetAim()
    clearExtCharConns()
    ext.hookedChar = nil
    ext.killerSoundsHooked = false
    clearExtUiConns()
    if ext.mainCharConn then
      pcall(function() ext.mainCharConn:Disconnect() end)
      ext.mainCharConn = nil
    end
  end

  rawset(_G, "CS_COMBAT_EXT", {
    setKillerM1Aim = function(v)
      ext.killerM1Aim = v and true or false
      v2.set("killerM1Aim", ext.killerM1Aim)
      syncCombatExtState()
    end,
    setJDInstantCrystal = function(v)
      if not EXPERIMENTAL_ON.JaneDoe then
        ext.jdInstantCrystal = false
        syncCombatExtState()
        return
      end
      ext.jdInstantCrystal = v and true or false
      v2.set("jdInstantCrystal", ext.jdInstantCrystal)
      syncCombatExtState()
    end,
    setJDCrystalAim = function(v)
      if not EXPERIMENTAL_ON.JaneDoe then
        ext.jdCrystalAim = false
        syncCombatExtState()
        return
      end
      ext.jdCrystalAim = v and true or false
      v2.set("jdCrystalAim", ext.jdCrystalAim)
      syncCombatExtState()
    end,
    setJDHatchetAim = function(v)
      if not EXPERIMENTAL_ON.JaneDoe then
        ext.jdHatchetAim = false
        syncCombatExtState()
        return
      end
      ext.jdHatchetAim = v and true or false
      v2.set("jdHatchetAim", ext.jdHatchetAim)
      syncCombatExtState()
    end,
    setVeeAutoTrick = function(v)
      if not EXPERIMENTAL_ON.Veeronica then
        ext.veeAutoTrick = false
        syncCombatExtState()
        return
      end
      ext.veeAutoTrick = v and true or false
      v2.set("veeAutoTrick", ext.veeAutoTrick)
      syncCombatExtState()
    end,
    setVeeTrickStam = function(v)
      if not EXPERIMENTAL_ON.Veeronica then
        ext.veeTrickStam = false
        syncCombatExtState()
        return
      end
      ext.veeTrickStam = v and true or false
      v2.set("veeTrickStam", ext.veeTrickStam)
      syncCombatExtState()
    end,
    setVeeSk8Ctrl = function(v)
      if not EXPERIMENTAL_ON.Veeronica then
        ext.veeSk8Ctrl = false
        syncCombatExtState()
        return
      end
      ext.veeSk8Ctrl = v and true or false
      v2.set("veeSk8Ctrl", ext.veeSk8Ctrl)
      syncCombatExtState()
    end,
    setVeeSk8Turn = function(n)
      ext.veeSk8Turn = math.clamp(tonumber(n) or 5.0, 1.0, 15.0)
      v2.set("veeSk8Turn", ext.veeSk8Turn)
      if ext.veeSk8Ctrl then
        syncVeeronicaConfigs(false)
      end
    end,
    setVeeWallRebound = function(v)
      if not EXPERIMENTAL_ON.Veeronica then
        ext.veeWallRebound = false
        syncCombatExtState()
        return
      end
      ext.veeWallRebound = v and true or false
      v2.set("veeWallRebound", ext.veeWallRebound)
      syncCombatExtState()
    end,
    setVeeAutoPhase = function(v)
      if not EXPERIMENTAL_ON.Veeronica then
        ext.veeAutoPhase = false
        syncCombatExtState()
        return
      end
      ext.veeAutoPhase = v and true or false
      v2.set("veeAutoPhase", ext.veeAutoPhase)
      syncCombatExtState()
    end,
    get = function(k)
      return ext[k]
    end,
    stop = stopCombatExt,
  })

  CFG_UI["KillerM1Aim"] = dodgeM1Sec.m1:AddToggle("KillerM1Aim", {
    Text = "M1 Aimbot",
    Default = ext.killerM1Aim,
    Callback = function(v)
      if uiBoot then return end
      pcall(function() _G.CS_COMBAT_EXT.setKillerM1Aim(v) end)
    end,
  })

  local survSelectBox = survTab:AddLeftGroupbox("Survivor Selector", "users")
  local guestTabbox = combatTab:AddLeftTabbox("Guest 1337")
  local guestPunchTab = guestTabbox:AddTab("Punch")
  local guestChargeTab = guestTabbox:AddTab("Charge")
  local guestHdtTab = guestTabbox:AddTab("HDT")
  if _G.CS_COMBAT_EXT then
    _G.CS_COMBAT_EXT._guestTabs = {
      tb = guestTabbox,
      punch = guestPunchTab,
      charge = guestChargeTab,
      hdt = guestHdtTab,
    }
  end

  local function setTabboxHolderVisible(tb, firstSubTab, vis)
    pcall(function()
      local h = (tb and (rawget(tb, "Holder") or rawget(tb, "BoxHolder") or rawget(tb, "Main")))
      if not (typeof(h) == "Instance" and h:IsA("GuiObject")) and firstSubTab then
        local c = rawget(firstSubTab, "Container") or rawget(firstSubTab, "Holder")
        if typeof(c) == "Instance" then
          local cur = c
          while cur.Parent and not cur.Parent:IsA("ScrollingFrame") do
            cur = cur.Parent
          end
          if cur and cur:IsA("GuiObject") then h = cur end
        end
      end
      if typeof(h) == "Instance" and h:IsA("GuiObject") then
        h.Visible = (vis == true)
      end
    end)
  end

  if EXPERIMENTAL_ON.JaneDoe then
    local survSpecTabbox = survTab:AddLeftTabbox("Jane Doe")
    local jdSec = survSpecTabbox:AddTab("Crystal")
    local veeTabbox = survTab:AddLeftTabbox("Veeronica")
    local veeSec = veeTabbox:AddTab("Sk8")
    Host.veeSec = veeSec
    local curSurvSel = "Jane Doe"
    Host.survPanels = Host.survPanels or {}
    local function syncSurvivorBoxes(sel)
      curSurvSel = sel
      setTabboxHolderVisible(survSpecTabbox, jdSec, sel == "Jane Doe")
      setTabboxHolderVisible(veeTabbox, veeSec, sel == "Veeronica")
      for panelName, panel in pairs(Host.survPanels) do
        setTabboxHolderVisible(panel.tabbox, panel.first, sel == panelName)
      end
    end
    Host.survRefresh = function() syncSurvivorBoxes(curSurvSel) end
    survSelectBox:AddDropdown("SelectSurvivor", {
      Text = "Select Survivor",
      Values = { "Jane Doe", "Veeronica", "Chance", "Shedletsky", "Two Time", "Elliot" },
      Default = "Jane Doe",
      Multi = false,
      Callback = function(val)
        syncSurvivorBoxes(val)
      end,
    })
    task.defer(syncSurvivorBoxes, "Jane Doe")
    CFG_UI["JDInstantCrystal"] = jdSec:AddToggle("JDInstantCrystal", {
      Text = "Instant Crystal Charge",
      Default = ext.jdInstantCrystal,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setJDInstantCrystal(v) end)
      end,
    })
    CFG_UI["JDCrystalAim"] = jdSec:AddToggle("JDCrystalAim", {
      Text = "Crystal Silent Aim",
      Default = ext.jdCrystalAim,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setJDCrystalAim(v) end)
      end,
    })
    CFG_UI["JDHatchetAim"] = jdSec:AddToggle("JDHatchetAim", {
      Text = "Hatchet Aim",
      Default = ext.jdHatchetAim,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setJDHatchetAim(v) end)
      end,
    })
    CFG_UI["VeeAutoTrick"] = veeSec:AddToggle("VeeAutoTrick", {
      Text = "Auto Trick (Sk8)",
      Default = ext.veeAutoTrick,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setVeeAutoTrick(v) end)
      end,
    })
    CFG_UI["VeeTrickStam"] = veeSec:AddToggle("VeeTrickStam", {
      Text = "Trick Stamina Boost (10)",
      Default = ext.veeTrickStam,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setVeeTrickStam(v) end)
      end,
    })
    CFG_UI["VeeSk8Ctrl"] = veeSec:AddToggle("VeeSk8Ctrl", {
      Text = "Sk8 Turn Control",
      Default = ext.veeSk8Ctrl,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setVeeSk8Ctrl(v) end)
      end,
    })
    CFG_UI["VeeSk8Turn"] = veeSec:AddSlider("VeeSk8Turn", {
      Text = "Sk8 Turn Sensitivity",
      Min = 1.0,
      Max = 15.0,
      Default = ext.veeSk8Turn,
      Rounding = 1,
      Callback = function(n)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setVeeSk8Turn(n) end)
      end,
    })
    CFG_UI["VeeWallRebound"] = veeSec:AddToggle("VeeWallRebound", {
      Text = "Sk8 Wall Rebound (Anti-Bonk)",
      Default = ext.veeWallRebound,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setVeeWallRebound(v) end)
      end,
    })
    CFG_UI["VeeAutoPhase"] = veeSec:AddToggle("VeeAutoPhase", {
      Text = "Auto Phase Boost",
      Default = ext.veeAutoPhase,
      Callback = function(v)
        if uiBoot then return end
        pcall(function() _G.CS_COMBAT_EXT.setVeeAutoPhase(v) end)
      end,
    })
  end

  local survAwareBox = survTab:AddRightGroupbox("Survivor Awareness", "eye")
  CFG_UI["HDecOn"] = survAwareBox:AddToggle("HDecOn", {
    Text = "Highlight Detection (Overhead)",
    Default = v2.get("hdecOn", false) and true or false,
    Callback = function(v)
      if uiBoot then return end
      pcall(function()
        if _G.CS_HDEC then _G.CS_HDEC.set(v) end
      end)
    end,
  })
  task.defer(syncCombatExtState)
end

do
  local hdec = {
    on = v2.get("hdecOn", false) and true or false,
    directExposed = false,
    directReason = nil,
    directRem = nil,
    timedUntil = 0,
    timedReason = nil,
    lastTriggerAt = {},
    minions = setmetatable({}, { __mode = "k" }),
    azurePlants = setmetatable({}, { __mode = "k" }),
    sprintingMod = nil,
    gui = nil,
    bb = nil,
    lbl = nil,
    hbConn = nil,
    hbAcc = 0,
    charConns = {},
    tempUiConns = {},
    statusUiConns = {},
    killerConns = {},
    folderConns = {},
    survCount = 0,
    catalogBuilt = false,
    revealAnims = {
      JohnDoe = {},
      ["1x1x1x1"] = {
        ["103951585216630"] = { label = "Unstable Eye", dur = 8.9 },
      },
      Slasher = {
        ["85591573377728"] = { label = "Raging Pace", dur = 16.0, nearestOnly = true },
      },
      Sixer = {
        ["117834850464068"] = { label = "Blood Hunt", dur = 25.0 },
      },
      c00lkidd = {
        ["18885915433"] = { label = "Pizza Delivery", dur = 6.0, nearestOnly = true },
      },
    },
    revealSounds = {
      JohnDoe = {
        ["90307135163105"] = { label = "404 Error", dur = 6.0 },
        ["125897321587591"] = { label = "404 Error", dur = 7.2 },
      },
      ["1x1x1x1"] = {
        ["91495033241141"] = { label = "Unstable Eye", dur = 8.9 },
        ["134037097890097"] = { label = "Unstable Eye", dur = 8.0 },
      },
      Slasher = {
        ["112390922764994"] = { label = "Raging Pace", dur = 16.0, nearestOnly = true },
      },
      Sixer = {
        ["72985187238486"] = { label = "Blood Hunt", dur = 25.0 },
        ["118681146051975"] = { label = "Infernal Cry", dur = 11.0, hitRadius = 16.0 },
      },
      c00lkidd = {
        ["128307808203038"] = { label = "Pizza Delivery", dur = 6.0, nearestOnly = true },
        ["118973549818395"] = { label = "Pizza Delivery", dur = 6.0, nearestOnly = true },
      },
    },
    statusesMod = nil,
    lastStatusesTry = 0,
  }

  local STATUS_REVEAL_KEYS = {
    "Atropa",
    "Hallucination",
    "Corrupted",
    "Revealed",
    "Highlighted",
    "Exposed",
    "Marked",
    "DigitalFootprint",
    "Subspaced",
  }
  local STATUS_REVEAL_MAP = {}
  for _, k in ipairs(STATUS_REVEAL_KEYS) do
    STATUS_REVEAL_MAP[k] = k
    STATUS_REVEAL_MAP[k:lower()] = k
  end

  local REVEAL_KILLER_RULES = {
    JohnDoe = {
      { keys = { "404errorerror" }, durKey = "404ErrorAuraRevealTime", defDur = 6.0, windup = 0, label = "404 Error" },
      { keys = { "404error", "404" }, durKey = "404ErrorAuraRevealTime", defDur = 6.0, windup = 1.2, label = "404 Error" },
    },
    ["1x1x1x1"] = {
      { keys = { "unstableeye" }, durKey = "UnstableEyeAuraDuration", defDur = 8.0, windup = 0.9, label = "Unstable Eye" },
    },
    Slasher = {
      { keys = { "enragedstart" }, durKey = "EnragedTime", extraDurKey = "EnragedAuraLingerTime", defDur = 16.0, windup = 0, label = "Raging Pace", nearestOnly = true },
    },
    Sixer = {
      { keys = { "bloodhuntactivate", "bloodhuntstart", "bloodhunt" }, durKey = "BloodHuntDuration", defDur = 25.0, windup = 0, label = "Blood Hunt" },
      { keys = { "cryhit" }, durKey = "CryHighlightDuration", defDur = 11.0, windup = 0, label = "Infernal Cry", hitRadius = 16.0 },
    },
    c00lkidd = {
      { keys = { "summonpizzadelivery", "pizzadeliverypunchground", "pizzadeliveryguyspawned" }, defDur = 6.0, windup = 0, label = "Pizza Delivery", nearestOnly = true },
    },
  }

  local function disconnectList(list)
    for i = #list, 1, -1 do
      local c = list[i]
      list[i] = nil
      if type(c) == "function" then
        pcall(c)
      else
        pcall(function() c:Disconnect() end)
      end
    end
  end

  local function isUndetectable(ch)
    ch = ch or (localPlayer and localPlayer.Character)
    if not ch then return false end
    if ch:GetAttribute("Undetectable") == true or ch:GetAttribute("Invisible") == true or ch:GetAttribute("Invisibility") == true then
      return true
    end
    return false
  end

  local function isMeNearestSurvivorTo(originPos, tolerance)
    if not originPos then return false end
    local myChar = localPlayer and localPlayer.Character
    local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local myHum = myChar and myChar:FindFirstChildOfClass("Humanoid")
    if not (myChar and myChar.Parent and myChar.Parent.Name == "Survivors" and myHrp and myHum and myHum.Health > 0) or isUndetectable(myChar) then
      return false
    end
    local myDist = (myHrp.Position - originPos).Magnitude
    local minOther = math.huge
    local otherAlive = 0
    local pf = workspaceService:FindFirstChild("Players")
    local sf = pf and pf:FindFirstChild("Survivors")
    if sf then
      for _, s in ipairs(sf:GetChildren()) do
        if s ~= myChar and s:IsA("Model") and not isUndetectable(s) then
          local sHrp = s:FindFirstChild("HumanoidRootPart")
          local sHum = s:FindFirstChildOfClass("Humanoid")
          if sHrp and sHum and sHum.Health > 0 then
            otherAlive += 1
            local d = (sHrp.Position - originPos).Magnitude
            if d < minOther then
              minOther = d
            end
          end
        end
      end
    end
    if otherAlive > 0 and myDist > 85 and minOther < myDist then
      return false
    end
    return myDist <= (minOther + (tonumber(tolerance) or 3.0))
  end

  local function ensureStatusesMod()
    if hdec.statusesMod then return hdec.statusesMod end
    local now = os.clock()
    if now - (hdec.lastStatusesTry or 0) < 1.5 then return nil end
    hdec.lastStatusesTry = now
    pcall(function()
      local mods = replicatedStorage:FindFirstChild("Modules")
      local gp = mods and mods:FindFirstChild("Gameplay")
      local stMod = gp and gp:FindFirstChild("Statuses")
      if stMod and stMod:IsA("ModuleScript") then
        local ok, m = pcall(require, stMod)
        if ok and type(m) == "table" then
          hdec.statusesMod = m
        end
      end
    end)
    return hdec.statusesMod
  end

  local function matchRevealKeyword(str)
    if type(str) ~= "string" or str == "" then return nil end
    local exact = STATUS_REVEAL_MAP[str] or STATUS_REVEAL_MAP[str:lower()]
    if exact then return exact end
    local low = str:lower()
    for _, kw in ipairs(STATUS_REVEAL_KEYS) do
      if low:find(kw:lower(), 1, true) then
        return kw
      end
    end
    return nil
  end

  local function getActiveRevealStatus(myChar)
    local sMod = ensureStatusesMod()
    if sMod and type(sMod.CurrentStatuses) == "table" then
      local myMap = sMod.CurrentStatuses[localPlayer] or (myChar and sMod.CurrentStatuses[myChar])
      if type(myMap) == "table" then
        for stKey, rec in pairs(myMap) do
          local matched = matchRevealKeyword(tostring(stKey))
          if matched and rec ~= nil then
            local rem = nil
            if type(rec) == "table" then
              local tReq = tonumber(rec.TimeRequired)
              local tPast = tonumber(rec.TimePast)
              if tReq and tPast then
                rem = math.max(0, tReq - tPast)
              end
            end
            if rem == nil or rem > 0.02 then
              return true, matched, rem
            end
          end
        end
      end
    end
    local pg = localPlayer and localPlayer:FindFirstChild("PlayerGui")
    local mu = pg and pg:FindFirstChild("MainUI")
    if mu then
      for _, sc in ipairs(mu:GetChildren()) do
        if sc.Name == "StatusContainer" then
          for _, ch in ipairs(sc:GetChildren()) do
            local matched = matchRevealKeyword(ch.Name)
            if matched then
              return true, matched, nil
            end
          end
        end
      end
    end
    return false, nil, nil
  end

  local function isForeignRevealHighlight(hl, myChar)
    if not (hl and hl:IsA("Highlight") and hl.Parent and myChar) then return false end
    if not hl.Enabled then return false end
    local nm = hl.Name
    if nm == "goodbai" or nm == "Highlight" or nm == "Sk8Highlight" or nm == "VFXHighlight" then
      return false
    end
    if hl:GetAttribute("CSHL") == true or nm == tostring(_G.__CS_HL_NAME) or nm == "External_Protected_HL" or nm == "NP_ObjHL" or nm == "NP_MapItemHL" or nm == "CSGenHL" then
      return false
    end
    if hl.FillTransparency >= 0.98 and hl.OutlineTransparency >= 0.98 then
      return false
    end
    local ad = hl.Adornee
    local targetsMe = (ad == myChar)
      or (typeof(ad) == "Instance" and ad:IsDescendantOf(myChar))
      or (ad == nil and hl:IsDescendantOf(myChar))
    if not targetsMe then return false end
    if nm == "PlayerAura" then return true end
    local p = hl.Parent
    if p and p.Name == "TemporaryUI" then
      local fc = hl.FillColor
      if fc.G > 0.65 and fc.R < 0.45 then
        return false
      end
      return true
    end
    return false
  end

  local function ensureHDecGui()
    if hdec.gui and hdec.gui.Parent and hdec.bb and hdec.bb.Parent and hdec.lbl then
      return hdec.bb, hdec.lbl
    end
    if hdec.gui then pcall(function() hdec.gui:Destroy() end) end
    local g = Instance.new("ScreenGui")
    g.Name = "CSHDecGui"
    g.ResetOnSpawn = false
    g.IgnoreGuiInset = true
    g.DisplayOrder = 540
    g.Parent = (gethui and gethui()) or game:GetService("CoreGui")

    local bb = Instance.new("BillboardGui")
    bb.Name = "CSHDecBB"
    bb.Size = UDim2.fromOffset(220, 28)
    bb.StudsOffsetWorldSpace = Vector3.new(0, 3.25, 0)
    bb.AlwaysOnTop = true
    bb.Enabled = false
    bb.Parent = g

    local fr = Instance.new("Frame")
    fr.Name = "Card"
    fr.Size = UDim2.fromScale(1, 1)
    fr.BackgroundColor3 = Color3.fromHex("#18080C")
    fr.BackgroundTransparency = 0.18
    fr.BorderSizePixel = 0
    fr.Parent = bb

    local cor = Instance.new("UICorner")
    cor.CornerRadius = UDim.new(0, 6)
    cor.Parent = fr

    local str = Instance.new("UIStroke")
    str.Color = Color3.fromRGB(255, 70, 70)
    str.Thickness = 1.5
    str.Transparency = 0.15
    str.Parent = fr

    local lbl = Instance.new("TextLabel")
    lbl.Name = "AlertText"
    lbl.Size = UDim2.fromScale(1, 1)
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 12
    lbl.TextColor3 = Color3.fromRGB(255, 230, 230)
    lbl.TextStrokeTransparency = 0.2
    lbl.TextStrokeColor3 = Color3.new(0, 0, 0)
    lbl.Text = "? REVEALED"
    lbl.Parent = fr

    hdec.gui, hdec.bb, hdec.lbl = g, bb, lbl
    return bb, lbl
  end

  local function stopHDecHb()
    if hdec.hbConn then
      pcall(function() hdec.hbConn:Disconnect() end)
      hdec.hbConn = nil
    end
  end

  local triggerTimedReveal
  local function checkActiveMinionTarget()
    local now = os.clock()
    local bestRem = nil
    for m, birthT in pairs(hdec.minions) do
      local age = now - birthT
      local mHum = (m and m.Parent) and m:FindFirstChildOfClass("Humanoid") or nil
      local mHrp = (m and m.Parent) and m:FindFirstChild("HumanoidRootPart") or nil
      if not (mHum and mHum.Health > 0 and mHrp and age < 30.0) then
        hdec.minions[m] = nil
      else
        if isMeNearestSurvivorTo(mHrp.Position, 3.0) then
          local rem = math.max(0, 30.0 - age)
          if not bestRem or rem > bestRem then
            bestRem = rem
          end
        end
      end
    end
    if next(hdec.azurePlants) ~= nil then
      local myChar = localPlayer and localPlayer.Character
      local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
      local myHum = myChar and myChar:FindFirstChildOfClass("Humanoid")
      if myChar and myChar.Parent and myChar.Parent.Name == "Survivors" and myHrp and myHum and myHum.Health > 0 and not isUndetectable(myChar) then
        local linVel = myHrp.AssemblyLinearVelocity
        local flatSpd = math.sqrt(linVel.X * linVel.X + linVel.Z * linVel.Z)
        local isRunning = (flatSpd >= 16.0)
        if not isRunning and flatSpd > 2.0 then
          if not hdec.sprintingMod then
            pcall(function()
              hdec.sprintingMod = require(replicatedStorage.Systems.Character.Game.Sprinting)
            end)
          end
          if type(hdec.sprintingMod) == "table" and hdec.sprintingMod.IsSprinting == true then
            isRunning = true
          end
        end
        local myPos = myHrp.Position
        local triggeredPlant = false
        for plant, rec in pairs(hdec.azurePlants) do
          if not (plant and plant.Parent and plant:IsDescendantOf(workspaceService)) then
            hdec.azurePlants[plant] = nil
          else
            local bp = rec.part
            if not (bp and bp.Parent) then
              bp = plant.PrimaryPart or plant:FindFirstChild("RootPart") or plant:FindFirstChildWhichIsA("BasePart", true)
              rec.part = bp
            end
            if bp then
              local d = (bp.Position - myPos).Magnitude
              if d <= (rec.radius or 20.0) then
                local plantActive = isRunning
                if not plantActive then
                  local snd = bp:FindFirstChildWhichIsA("Sound") or plant:FindFirstChildWhichIsA("Sound")
                  if snd and snd.IsPlaying then
                    plantActive = true
                  end
                end
                if plantActive then
                  triggeredPlant = true
                  break
                end
              end
            end
          end
        end
        if triggeredPlant and triggerTimedReveal then
          if hdec.timedReason == "Azure Plant" then
            hdec.lastTriggerAt["Azure Plant"] = 0
          end
          triggerTimedReveal(3.0, "Azure Plant")
        end
      end
    end
    if bestRem then
      return true, "Pizza Target", bestRem
    end
    return false, nil, nil
  end

  local function checkRawDirectExposure()
    local myChar = localPlayer and localPlayer.Character
    if not (myChar and myChar.Parent and myChar.Parent.Name == "Survivors") or isUndetectable(myChar) then
      return false, nil, nil
    end
    if myChar:GetAttribute("Revealed") == true or myChar:GetAttribute("Highlighted") == true then
      return true, "Attribute", nil
    end
    local hasSt, stName, stRem = getActiveRevealStatus(myChar)
    if hasSt then
      return true, stName, stRem
    end
    local hasMinion, minionName, minionRem = checkActiveMinionTarget()
    if hasMinion then
      return true, minionName, minionRem
    end
    for _, d in ipairs(myChar:GetChildren()) do
      if d:IsA("Highlight") and isForeignRevealHighlight(d, myChar) then
        return true, (d.Name == "PlayerAura" and "PlayerAura" or "Highlight"), nil
      end
    end
    local pg = localPlayer:FindFirstChild("PlayerGui")
    local tempUi = pg and pg:FindFirstChild("TemporaryUI")
    if tempUi then
      for _, ch in ipairs(tempUi:GetChildren()) do
        if ch:IsA("Highlight") and isForeignRevealHighlight(ch, myChar) then
          return true, (ch.Name == "PlayerAura" and "PlayerAura" or "Highlight"), nil
        end
        if ch.Name == "PlayerAura" then
          local okAd, ad = pcall(function() return (ch :: any).Adornee end)
          if okAd and (ad == myChar or (typeof(ad) == "Instance" and ad:IsDescendantOf(myChar))) then
            return true, "PlayerAura", nil
          end
        end
      end
    end
    local myHum = myChar:FindFirstChildOfClass("Humanoid")
    local containers = {
      myHum and myHum:FindFirstChild("Status"),
      myChar:FindFirstChild("StatusEffects"),
      myChar:FindFirstChild("Effects"),
    }
    for _, folder in ipairs(containers) do
      if folder then
        for _, item in ipairs(folder:GetChildren()) do
          local matched = matchRevealKeyword(item.Name)
          if matched then
            return true, matched, nil
          end
        end
      end
    end
    return false, nil, nil
  end

  local evaluateDirectExposure
  local function syncHDecVisual()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not hdec.on then
      if hdec.bb then hdec.bb.Enabled = false end
      stopHDecHb()
      return
    end
    local myChar = localPlayer and localPlayer.Character
    if not (myChar and myChar.Parent and myChar.Parent.Name == "Survivors") or isUndetectable(myChar) then
      hdec.directExposed = false
      hdec.directReason = nil
      hdec.directRem = nil
      hdec.timedUntil = 0
      hdec.timedReason = nil
      if hdec.bb then hdec.bb.Enabled = false end
      stopHDecHb()
      return
    end
    local now = os.clock()
    local remTimed = hdec.timedUntil - now
    local activeTimed = remTimed > 0
    if not activeTimed and hdec.timedUntil > 0 then
      hdec.timedUntil = 0
      hdec.timedReason = nil
    end
    local hasMinions = next(hdec.minions) ~= nil or next(hdec.azurePlants) ~= nil
    if not hdec.directExposed and not activeTimed then
      if hdec.bb then hdec.bb.Enabled = false end
      if not hasMinions then
        stopHDecHb()
        return
      end
    end

    if hdec.directExposed or activeTimed then
      local adornee = myChar:FindFirstChild("Head") or myChar:FindFirstChild("HumanoidRootPart")
      if not adornee then
        if hdec.bb then hdec.bb.Enabled = false end
        stopHDecHb()
        return
      end

      local bb, lbl = ensureHDecGui()
      if bb.Adornee ~= adornee then
        bb.Adornee = adornee
      end
      local txt = string.format("? REVEALED (%s)", tostring(hdec.directReason or "Aura"))
      if activeTimed then
        txt = string.format("? REVEALED: %s [%.1fs]", tostring(hdec.timedReason or "Aura"), remTimed)
      else
        if type(hdec.directRem) == "number" and hdec.directRem > 0 then
          txt = string.format("? REVEALED: %s [%.1fs]", tostring(hdec.directReason or "Status"), hdec.directRem)
        end
      end
      if lbl.Text ~= txt then
        lbl.Text = txt
      end
      if not bb.Enabled then
        bb.Enabled = true
      end
    end

    if not hdec.hbConn then
      hdec.hbAcc = 0
      hdec.hbConn = runService.Heartbeat:Connect(function(dt)
        if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not hdec.on then
          syncHDecVisual()
          return
        end
        hdec.hbAcc += (dt or 0.016)
        if hdec.hbAcc < 0.10 then return end
        hdec.hbAcc = 0
        if (hdec.directExposed or next(hdec.minions) ~= nil or next(hdec.azurePlants) ~= nil) and evaluateDirectExposure then
          evaluateDirectExposure()
        else
          syncHDecVisual()
        end
      end)
    end
  end

  evaluateDirectExposure = function()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not hdec.on then return end
    local found, reason, rem = checkRawDirectExposure()
    hdec.directExposed = found
    hdec.directReason = reason
    hdec.directRem = rem
    syncHDecVisual()
  end

  triggerTimedReveal = function(duration, reason)
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not hdec.on then return end
    local myChar = localPlayer and localPlayer.Character
    if not (myChar and myChar.Parent and myChar.Parent.Name == "Survivors") or isUndetectable(myChar) then
      return
    end
    local now = os.clock()
    local dur = tonumber(duration) or 6.0
    local rStr = tostring(reason or "Aura Reveal")
    local lastAt = hdec.lastTriggerAt[rStr] or 0
    if hdec.timedReason == rStr and hdec.timedUntil > now then
      if (now - lastAt) <= 2.2 then
        local cand = lastAt + dur
        if cand > hdec.timedUntil then
          hdec.timedUntil = cand
        end
      else
        hdec.timedUntil = now + dur
        hdec.lastTriggerAt[rStr] = now
      end
    else
      local newUntil = now + dur
      if newUntil > hdec.timedUntil then
        hdec.timedUntil = newUntil
        hdec.timedReason = rStr
        hdec.lastTriggerAt[rStr] = now
      end
    end
    syncHDecVisual()
  end

  local function harvestRevealCatalog()
    if hdec.catalogBuilt then return end
    hdec.catalogBuilt = true
    pcall(function()
      local assets = replicatedStorage:FindFirstChild("Assets")
      if not assets then return end
      local function extractIds(val, outTbl, infoObj, depth)
        if (depth or 0) > 3 or val == nil then return end
        if type(val) == "string" or type(val) == "number" then
          local id = tostring(val):match("%d+")
          if id and not outTbl[id] then outTbl[id] = infoObj end
          return
        end
        if typeof(val) == "Instance" and (val:IsA("Animation") or val:IsA("Sound")) then
          local raw = val:IsA("Animation") and val.AnimationId or val.SoundId
          local id = tostring(raw):match("%d+")
          if id and not outTbl[id] then outTbl[id] = infoObj end
          return
        end
        if type(val) == "table" then
          for _, v in pairs(val) do
            extractIds(v, outTbl, infoObj, (depth or 0) + 1)
          end
        end
      end
      local function scanSubTable(subTbl, outTbl, r, info)
        if type(subTbl) ~= "table" then return end
        for k, v in pairs(subTbl) do
          local kl = tostring(k):lower()
          for _, kw in ipairs(r.keys) do
            if kl:find(kw, 1, true) then
              extractIds(v, outTbl, info, 0)
              break
            end
          end
        end
      end
      local function scanCfgMod(cfgMod, kName, baseCfg)
        if not (cfgMod and cfgMod:IsA("ModuleScript")) then return end
        local ok, cfg = pcall(require, cfgMod)
        if not (ok and type(cfg) == "table") then return end
        local rules = REVEAL_KILLER_RULES[kName]
        if not rules then return end
        local kAnims = hdec.revealAnims[kName] or {}
        hdec.revealAnims[kName] = kAnims
        local kSnds = hdec.revealSounds[kName] or {}
        hdec.revealSounds[kName] = kSnds
        for _, r in ipairs(rules) do
          local baseDur = (r.durKey and (tonumber(cfg[r.durKey]) or (baseCfg and tonumber(baseCfg[r.durKey])))) or r.defDur
          local extraDur = (r.extraDurKey and (tonumber(cfg[r.extraDurKey]) or (baseCfg and tonumber(baseCfg[r.extraDurKey])))) or 0
          local dur = baseDur + extraDur + (r.windup or 0)
          local info = { label = r.label, dur = dur, nearestOnly = r.nearestOnly, hitRadius = r.hitRadius }
          scanSubTable(cfg.Animations, kAnims, r, info)
          scanSubTable(cfg.Sounds, kSnds, r, info)
        end
        return cfg
      end
      local killersFolder = assets:FindFirstChild("Killers")
      local skinsKillers = assets:FindFirstChild("Skins") and assets.Skins:FindFirstChild("Killers")
      for kName in pairs(REVEAL_KILLER_RULES) do
        local kDir = killersFolder and killersFolder:FindFirstChild(kName)
        local baseCfg = kDir and scanCfgMod(kDir:FindFirstChild("Config"), kName, nil)
        local skDir = skinsKillers and skinsKillers:FindFirstChild(kName)
        if skDir then
          for _, sk in ipairs(skDir:GetChildren()) do
            scanCfgMod(sk:FindFirstChild("Config"), kName, baseCfg)
          end
        end
      end
    end)
  end

  local function bindTempUi()
    disconnectList(hdec.tempUiConns)
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
    local pg = localPlayer and localPlayer:FindFirstChild("PlayerGui")
    if not pg then return end
    local tempUi = pg:FindFirstChild("TemporaryUI")
    if tempUi then
      hdec.tempUiConns[#hdec.tempUiConns + 1] = tempUi.ChildAdded:Connect(function()
        task.defer(evaluateDirectExposure)
      end)
      hdec.tempUiConns[#hdec.tempUiConns + 1] = tempUi.ChildRemoved:Connect(function()
        task.defer(evaluateDirectExposure)
      end)
    end
  end

  local function bindStatusContainer()
    disconnectList(hdec.statusUiConns)
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
    local pg = localPlayer and localPlayer:FindFirstChild("PlayerGui")
    local mu = pg and pg:FindFirstChild("MainUI")
    if mu then
      for _, sc in ipairs(mu:GetChildren()) do
        if sc.Name == "StatusContainer" then
          hdec.statusUiConns[#hdec.statusUiConns + 1] = sc.ChildAdded:Connect(function()
            task.defer(evaluateDirectExposure)
          end)
          hdec.statusUiConns[#hdec.statusUiConns + 1] = sc.ChildRemoved:Connect(function()
            task.defer(evaluateDirectExposure)
          end)
        end
      end
    end
    local sMod = ensureStatusesMod()
    if sMod then
      local function hookStatusSig(sig)
        if type(sig) ~= "table" and typeof(sig) ~= "RBXScriptSignal" then return end
        local ok, conn = pcall(function()
          return sig:Connect(function(plr)
            if plr == nil or plr == localPlayer or plr == localPlayer.Character then
              task.defer(evaluateDirectExposure)
            end
          end)
        end)
        if ok and conn then
          hdec.statusUiConns[#hdec.statusUiConns + 1] = function()
            if type(conn) == "table" or typeof(conn) == "RBXScriptConnection" then
              if conn.Disconnect then
                pcall(function() conn:Disconnect() end)
              elseif conn.Destroy then
                pcall(function() conn:Destroy() end)
              end
            end
          end
        end
      end
      hookStatusSig(sMod.StatusApplied)
      hookStatusSig(sMod.StatusUpdated)
      hookStatusSig(sMod.StatusRemoved)
    end
  end

  local function bindMyCharacter(ch)
    disconnectList(hdec.charConns)
    hdec.directExposed = false
    hdec.directReason = nil
    hdec.directRem = nil
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on and ch) then
      syncHDecVisual()
      return
    end
    hdec.charConns[#hdec.charConns + 1] = ch:GetAttributeChangedSignal("Undetectable"):Connect(evaluateDirectExposure)
    hdec.charConns[#hdec.charConns + 1] = ch:GetAttributeChangedSignal("Invisible"):Connect(evaluateDirectExposure)
    hdec.charConns[#hdec.charConns + 1] = ch:GetAttributeChangedSignal("Invisibility"):Connect(evaluateDirectExposure)
    hdec.charConns[#hdec.charConns + 1] = ch:GetAttributeChangedSignal("Revealed"):Connect(evaluateDirectExposure)
    hdec.charConns[#hdec.charConns + 1] = ch:GetAttributeChangedSignal("Highlighted"):Connect(evaluateDirectExposure)
    local hookedStatusFolders = {}
    local function bindStatusSubfolder(f)
      if not (f and (f.Name == "StatusEffects" or f.Name == "Effects" or f.Name == "Status")) or hookedStatusFolders[f] then
        return
      end
      hookedStatusFolders[f] = true
      hdec.charConns[#hdec.charConns + 1] = f.ChildAdded:Connect(function()
        task.defer(evaluateDirectExposure)
      end)
      hdec.charConns[#hdec.charConns + 1] = f.ChildRemoved:Connect(function()
        task.defer(evaluateDirectExposure)
      end)
    end
    for _, subName in ipairs({ "StatusEffects", "Effects" }) do
      bindStatusSubfolder(ch:FindFirstChild(subName))
    end
    local myHum = ch:FindFirstChildOfClass("Humanoid")
    if myHum then
      bindStatusSubfolder(myHum:FindFirstChild("Status"))
    end
    hdec.charConns[#hdec.charConns + 1] = ch.ChildAdded:Connect(function(d)
      if d:IsA("Highlight") then
        task.defer(evaluateDirectExposure)
      elseif d.Name == "StatusEffects" or d.Name == "Effects" then
        bindStatusSubfolder(d)
        task.defer(evaluateDirectExposure)
      end
    end)
    hdec.charConns[#hdec.charConns + 1] = ch.ChildRemoved:Connect(function(d)
      if d:IsA("Highlight") or d.Name == "StatusEffects" or d.Name == "Effects" then
        task.defer(evaluateDirectExposure)
      end
    end)
    hdec.charConns[#hdec.charConns + 1] = ch.AncestryChanged:Connect(function()
      task.defer(evaluateDirectExposure)
    end)
    task.defer(evaluateDirectExposure)
  end

  local function unhookKillerReveal(k)
    local c = hdec.killerConns[k]
    if c then
      hdec.killerConns[k] = nil
      pcall(function() c:Disconnect() end)
    end
  end

  local function hookKillerForReveal(k)
    if not (k and k:IsA("Model") and k.Parent and hdec.on) or hdec.killerConns[k] then return end
    local subConns = {}
    local sndMap = {}
    local function dropAll()
      hdec.killerConns[k] = nil
      for s, fn in pairs(sndMap) do
        sndMap[s] = nil
        pcall(fn)
      end
      disconnectList(subConns)
    end
    hdec.killerConns[k] = { Disconnect = dropAll }

    local function getKillerBaseName()
      return tostring(k:GetAttribute("CharacterName") or k.Name):gsub("^[!#]", "")
    end

    local function dispatchRevealInfo(info, srcInst)
      if not info then return end
      if info.hitRadius then
        local myChar = localPlayer and localPlayer.Character
        local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
        if not myHrp then return end
        local hitMe = (srcInst and myChar and srcInst:IsDescendantOf(myChar)) or false
        if not hitMe and srcInst then
          local p = srcInst.Parent
          while p and p ~= workspaceService and not p:IsA("BasePart") do
            p = p.Parent
          end
          if p and p:IsA("BasePart") and (p.Position - myHrp.Position).Magnitude <= info.hitRadius then
            hitMe = true
          end
        end
        if not hitMe then return end
      end
      if info.nearestOnly then
        local kHrp = k:FindFirstChild("HumanoidRootPart")
        if not (kHrp and isMeNearestSurvivorTo(kHrp.Position, 3.0)) then
          return
        end
      end
      triggerTimedReveal(info.dur, info.label)
    end

    local function checkKillerSound(snd)
      if not (hdec.on and snd and snd.Parent) then return end
      local sid = tostring(snd.SoundId):match("%d+")
      local kBase = getKillerBaseName()
      local kSnds = hdec.revealSounds[kBase]
      local info = (sid and kSnds) and kSnds[sid] or nil
      if info then
        dispatchRevealInfo(info, snd)
      end
    end

    local function bindKillerSound(d)
      if not (d and d:IsA("Sound") and d.Parent) or sndMap[d] then return end
      local cPlay, cPlaying, cId, cAnc
      local function dropSnd()
        sndMap[d] = nil
        if cPlay then pcall(function() cPlay:Disconnect() end) cPlay = nil end
        if cPlaying then pcall(function() cPlaying:Disconnect() end) cPlaying = nil end
        if cId then pcall(function() cId:Disconnect() end) cId = nil end
        if cAnc then pcall(function() cAnc:Disconnect() end) cAnc = nil end
      end
      sndMap[d] = dropSnd
      cPlay = d.Played:Connect(function() checkKillerSound(d) end)
      cPlaying = d:GetPropertyChangedSignal("IsPlaying"):Connect(function()
        if d.IsPlaying then checkKillerSound(d) end
      end)
      cId = d:GetPropertyChangedSignal("SoundId"):Connect(function()
        if d.IsPlaying then checkKillerSound(d) end
      end)
      cAnc = d.AncestryChanged:Connect(function(_, parent)
        if not parent then dropSnd() end
      end)
      if d.IsPlaying then checkKillerSound(d) end
    end

    local function checkSpeedMult(child)
      if not (hdec.on and child and k.Parent) then return end
      local nm = child.Name
      if nm == "404Error" then
        dispatchRevealInfo({ label = "404 Error", dur = 7.2 }, child)
      end
      if nm == "UnstableEye" then
        dispatchRevealInfo({ label = "Unstable Eye", dur = 8.9 }, child)
      end
      if nm:upper() == "ENRAGED" or nm == "RagingPace" then
        dispatchRevealInfo({ label = "Raging Pace", dur = 16.0, nearestOnly = true }, child)
      end
      if nm:find("BloodHunt", 1, true) then
        dispatchRevealInfo({ label = "Blood Hunt", dur = 25.0 }, child)
      end
    end

    local function bindSpeedMultipliersFolder(sm)
      if not (sm and sm.Parent == k) then return end
      for _, ch in ipairs(sm:GetChildren()) do
        checkSpeedMult(ch)
      end
      subConns[#subConns + 1] = sm.ChildAdded:Connect(function(ch)
        task.defer(checkSpeedMult, ch)
      end)
    end

    local sm0 = k:FindFirstChild("SpeedMultipliers")
    if sm0 then bindSpeedMultipliersFolder(sm0) end
    subConns[#subConns + 1] = k.ChildAdded:Connect(function(ch)
      if ch.Name == "SpeedMultipliers" then
        task.defer(bindSpeedMultipliersFolder, ch)
      end
    end)

    for _, d in ipairs(k:GetDescendants()) do
      if d:IsA("Sound") then bindKillerSound(d) end
    end
    subConns[#subConns + 1] = k.DescendantAdded:Connect(function(d)
      if d:IsA("Sound") then task.defer(bindKillerSound, d) end
    end)
    subConns[#subConns + 1] = k.AncestryChanged:Connect(function(_, parent)
      if not parent then dropAll() end
    end)

    task.spawn(function()
      local hum = k:FindFirstChildOfClass("Humanoid") or k:WaitForChild("Humanoid", 5)
      local an = hum and (hum:FindFirstChildOfClass("Animator") or hum:WaitForChild("Animator", 5))
      if not (an and k.Parent and hdec.killerConns[k]) then return end
      subConns[#subConns + 1] = an.AnimationPlayed:Connect(function(track)
        if not hdec.on then return end
        local anim = track and track.Animation
        local aid = anim and tostring(anim.AnimationId):match("%d+")
        local kBase = getKillerBaseName()
        local kAnims = hdec.revealAnims[kBase]
        local info = (aid and kAnims) and kAnims[aid] or nil
        if not info then
          local aName = ((anim and anim.Name) or (track and track.Name) or ""):lower()
          local rules = REVEAL_KILLER_RULES[kBase]
          if rules and aName ~= "" then
            for _, r in ipairs(rules) do
              for _, kw in ipairs(r.keys) do
                if aName:find(kw, 1, true) then
                  info = { label = r.label, dur = r.defDur + (r.windup or 0), nearestOnly = r.nearestOnly, hitRadius = r.hitRadius }
                  break
                end
              end
              if info then break end
            end
          end
        end
        if info then
          dispatchRevealInfo(info, k)
        end
      end)
    end)
  end

  local bindWorldFolders
  local function scheduleBindWorldFolders()
    if hdec.bindWorldQueued then return end
    hdec.bindWorldQueued = true
    task.defer(function()
      hdec.bindWorldQueued = false
      if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on then
        bindWorldFolders()
      end
    end)
  end

  bindWorldFolders = function()
    hdec.bindWorldQueued = false
    disconnectList(hdec.folderConns)
    for k in pairs(hdec.killerConns) do unhookKillerReveal(k) end
    table.clear(hdec.minions)
    table.clear(hdec.azurePlants)
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end

    local pf = workspaceService:FindFirstChild("Players")
    local kf = pf and pf:FindFirstChild("Killers")
    if pf then
      hdec.folderConns[#hdec.folderConns + 1] = pf.ChildAdded:Connect(function(ch)
        if ch.Name == "Killers" or ch.Name == "Survivors" then
          scheduleBindWorldFolders()
        end
      end)
      if kf then
        for _, k in ipairs(kf:GetChildren()) do
          hookKillerForReveal(k)
        end
        hdec.folderConns[#hdec.folderConns + 1] = kf.ChildAdded:Connect(function(ch)
          task.delay(0.15, function()
            if hdec.on and ch.Parent then hookKillerForReveal(ch) end
          end)
        end)
        hdec.folderConns[#hdec.folderConns + 1] = kf.ChildRemoved:Connect(unhookKillerReveal)
      end

      local sf = pf:FindFirstChild("Survivors")
      if sf then
        hdec.survCount = #sf:GetChildren()
        hdec.folderConns[#hdec.folderConns + 1] = sf.ChildAdded:Connect(function()
          hdec.survCount = #sf:GetChildren()
        end)
        hdec.folderConns[#hdec.folderConns + 1] = sf.ChildRemoved:Connect(function()
          local prev = hdec.survCount
          local remList = sf:GetChildren()
          local cur = #remList
          hdec.survCount = cur
          if prev >= 2 and cur == 1 and remList[1] == localPlayer.Character then
            triggerTimedReveal(5.0, "LMS Aura")
          end
        end)
      end
    end

    local mp = workspaceService:FindFirstChild("Map")
    if mp then
      hdec.folderConns[#hdec.folderConns + 1] = mp.ChildAdded:Connect(function(ch)
        if ch.Name == "Ingame" then
          scheduleBindWorldFolders()
        end
      end)
      local ing = mp:FindFirstChild("Ingame")
      if ing then
        local function hasCoolkiddKiller()
          if not kf then return false end
          for _, k in ipairs(kf:GetChildren()) do
            local kb = tostring(k:GetAttribute("CharacterName") or k.Name):gsub("^[!#]", "")
            if kb == "c00lkidd" then return true end
          end
          return false
        end
        local function checkIngameMinion(m)
          if not (hdec.on and m and m:IsA("Model") and m.Parent == ing) then return end
          if players:GetPlayerFromCharacter(m) or players:FindFirstChild(m.Name) then return end
          local nm = m.Name
          if nm == "GroundBulbModel" or nm == "GroundBulb" or nm == "VineModel" then
            local bp = m.PrimaryPart or m:FindFirstChild("RootPart") or m:FindFirstChildWhichIsA("BasePart", true)
            if bp then
              local rad = (nm == "VineModel") and 20.0 or 30.0
              hdec.azurePlants[m] = { radius = rad, part = bp }
              task.defer(evaluateDirectExposure)
            end
            return
          end
          if nm:find("Sentry") or nm:find("Dispenser") then return end
          local isPizzaName = nm:lower():find("pizza", 1, true) ~= nil
          if not (isPizzaName or hasCoolkiddKiller()) then return end
          local hum = m:FindFirstChildOfClass("Humanoid")
          if hum and hum.Health > 0 and hum.WalkSpeed > 0 and hum.WalkSpeed ~= 16 and hum.WalkSpeed ~= 26 then
            if not hdec.minions[m] then
              hdec.minions[m] = os.clock()
            end
            task.defer(evaluateDirectExposure)
          end
        end
        for _, ch in ipairs(ing:GetChildren()) do
          checkIngameMinion(ch)
        end
        hdec.folderConns[#hdec.folderConns + 1] = ing.ChildAdded:Connect(function(ch)
          if ch:IsA("Model") then
            task.delay(0.2, function()
              checkIngameMinion(ch)
            end)
          end
        end)
        hdec.folderConns[#hdec.folderConns + 1] = ing.ChildRemoved:Connect(function(ch)
          if hdec.minions[ch] or hdec.azurePlants[ch] then
            hdec.minions[ch] = nil
            hdec.azurePlants[ch] = nil
            task.defer(evaluateDirectExposure)
          end
        end)
      end
    end
  end

  local function stopHDec()
    hdec.bindWorldQueued = false
    hdec.directExposed = false
    hdec.directReason = nil
    hdec.directRem = nil
    hdec.timedUntil = 0
    hdec.timedReason = nil
    table.clear(hdec.lastTriggerAt)
    table.clear(hdec.minions)
    table.clear(hdec.azurePlants)
    stopHDecHb()
    disconnectList(hdec.charConns)
    disconnectList(hdec.tempUiConns)
    disconnectList(hdec.statusUiConns)
    disconnectList(hdec.folderConns)
    if hdec.rootConns then
      disconnectList(hdec.rootConns)
    end
    for k in pairs(hdec.killerConns) do unhookKillerReveal(k) end
    if hdec.gui then
      pcall(function() hdec.gui:Destroy() end)
      hdec.gui, hdec.bb, hdec.lbl = nil, nil, nil
    end
  end

  local function startHDec()
    stopHDec()
    if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
    hdec.rootConns = hdec.rootConns or {}
    harvestRevealCatalog()
    bindTempUi()
    bindStatusContainer()
    bindWorldFolders()
    if localPlayer.Character then
      bindMyCharacter(localPlayer.Character)
    end
    hdec.rootConns[#hdec.rootConns + 1] = localPlayer.CharacterAdded:Connect(function(ch)
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
      hdec.timedUntil = 0
      hdec.timedReason = nil
      task.delay(0.35, function()
        if __PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on and localPlayer.Character == ch then
          bindTempUi()
          bindStatusContainer()
          bindWorldFolders()
          bindMyCharacter(ch)
        end
      end)
    end)
    local pg = localPlayer:FindFirstChild("PlayerGui")
    if pg then
      local hookedMainUi = nil
      local function bindMainUiForStatus(mu)
        if not (mu and mu.Parent == pg) or hookedMainUi == mu then return end
        hookedMainUi = mu
        hdec.rootConns[#hdec.rootConns + 1] = mu.ChildAdded:Connect(function(ch)
          if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
          if ch.Name == "StatusContainer" then
            task.defer(bindStatusContainer)
            task.defer(evaluateDirectExposure)
          end
        end)
      end
      local mu0 = pg:FindFirstChild("MainUI")
      if mu0 then bindMainUiForStatus(mu0) end
      hdec.rootConns[#hdec.rootConns + 1] = pg.ChildAdded:Connect(function(ch)
        if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
        if ch.Name == "TemporaryUI" then
          task.defer(bindTempUi)
          task.defer(evaluateDirectExposure)
        end
        if ch.Name == "MainUI" then
          task.defer(bindMainUiForStatus, ch)
          task.defer(bindStatusContainer)
          task.defer(evaluateDirectExposure)
        end
      end)
    end
    hdec.rootConns[#hdec.rootConns + 1] = workspaceService.ChildAdded:Connect(function(ch)
      if not (__PLUS_GEN_ALIVE and not _G.__CS_KILLED and hdec.on) then return end
      if ch.Name == "Players" or ch.Name == "Map" then
        scheduleBindWorldFolders()
      end
    end)
  end

  rawset(_G, "CS_HDEC", {
    get = function() return hdec.on end,
    set = function(v)
      hdec.on = v and true or false
      v2.set("hdecOn", hdec.on)
      if hdec.on then startHDec() else stopHDec() end
      return hdec.on
    end,
    stop = function()
      hdec.on = false
      stopHDec()
    end,
    status = function()
      return {
        on = hdec.on,
        direct = hdec.directExposed,
        directReason = hdec.directReason,
        directRem = hdec.directRem,
        timedRem = math.max(0, hdec.timedUntil - os.clock()),
        timedReason = hdec.timedReason,
        hb = (hdec.hbConn ~= nil),
      }
    end,
  })

  if hdec.on then
    task.defer(startHDec)
  end
end

local stamCore = {
	run = false,
	statsApplied = false,
	conns = {},
	neg = nil,
	origMod = nil,
	origChar = nil,
	memo = { m = nil, t = 0 },
	fire = { v = nil, t = 0 },
	val = { inf = false },
	surv = { on = false, max = 100, min = 0, loss = 10, gain = 20, sprint = 26 },
	killer = { on = false, max = 110, min = 0, loss = 9.5, gain = 21, sprint = 28 },
	view = { conn = nil, dragConns = {}, pos = nil, gui = nil, lbl = nil, lastV = nil, lastM = nil, sim = nil },
	mgmt = { conn = nil, charConn = nil, on = false, pct = 10, locked = false },
}
function stamCore.guard()
	local ch = localPlayer.Character
	if not ch or (ch.Parent and ch.Parent.Name == "Spectating") then
		stamCore._cachedChar, stamCore._cachedHum, stamCore._cachedRoot = nil, nil, nil
		return true
	end
	local hu = stamCore._cachedHum
	if ch ~= stamCore._cachedChar or not (hu and hu.Parent == ch) then
		stamCore._cachedChar = ch
		hu = ch:FindFirstChildOfClass("Humanoid")
		stamCore._cachedHum = hu
		stamCore._cachedRoot = ch:FindFirstChild("HumanoidRootPart")
	end
	if not hu or hu.Health <= 0 then
		stamCore._cachedChar, stamCore._cachedHum, stamCore._cachedRoot = nil, nil, nil
		return true
	end
	return false
end
function stamCore.mod()
	local now = tick()
	if stamCore.memo.m and now - stamCore.memo.t < 2 then return stamCore.memo.m end
	local ok, mod = pcall(function() return require(replicatedStorage.Systems.Character.Game.Sprinting) end)
	if ok and mod then stamCore.memo.m, stamCore.memo.t = mod, now return mod end
	return nil
end
function stamCore.activeRoleCfg()
	local ch = localPlayer.Character
	local p = ch and ch.Parent
	local pName = p and p.Name
	if pName == "Survivors" then
		return stamCore.surv
	elseif pName == "Killers" then
		return stamCore.killer
	end
	return nil
end
function stamCore.calcSprintMult(mod)
	local mult = 1
	if mod and type(mod.SprintMultipliers) == "table" then
		for _, m in pairs(mod.SprintMultipliers) do
			if type(m) == "number" then mult = mult * m end
		end
	end
	return mult
end
function stamCore.captureOrig(mod)
	local ch = localPlayer.Character
	local p = ch and ch.Parent
	local pName = p and p.Name
	if not ch or (pName ~= "Survivors" and pName ~= "Killers") then return end
	if not mod or not (mod.Character == ch or mod.DefaultsSet == true) then return end
	if not stamCore.origMod or stamCore.origChar ~= ch then
		stamCore.origChar = ch
		stamCore.origMod = {
			max = mod.MaxStamina,
			min = mod.MinStamina,
			loss = mod.StaminaLoss,
			gain = mod.StaminaGain,
			sprint = mod.SprintSpeed,
			curSprint = mod.CurrentSprintSpeed,
		}
	end
end
function stamCore.restoreStatsOnly(mod)
	pcall(function()
		mod = mod or stamCore.mod()
		if not mod then return end
		local o = stamCore.origMod
		if o then
			if o.max ~= nil then mod.MaxStamina = o.max end
			if o.min ~= nil then mod.MinStamina = o.min end
			if o.loss ~= nil then mod.StaminaLoss = o.loss end
			if o.gain ~= nil then mod.StaminaGain = o.gain end
			if o.sprint ~= nil then
				local mult = stamCore.calcSprintMult(mod)
				local prevCur = mod.CurrentSprintSpeed or mod.SprintSpeed
				local targetCur = o.sprint * mult
				mod.SprintSpeed = o.sprint
				mod.CurrentSprintSpeed = targetCur
				if prevCur ~= targetCur then
					pcall(function() mod:Resync() end)
				end
			end
		else
			mod.MinStamina = 0
		end
		if type(mod.Stamina) == "number" and type(mod.MaxStamina) == "number" then
			mod.Stamina = math.clamp(mod.Stamina, 0, mod.MaxStamina)
		end
		stamCore.statsApplied = false
	end)
end
function stamCore.restoreMod()
	pcall(function()
		local mod = stamCore.mod()
		if not mod then return end
		mod.StaminaLossDisabled = false
		stamCore.restoreStatsOnly(mod)
	end)
end
function stamCore.apply(mod)
	local ch = localPlayer.Character
	if ch ~= stamCore.origChar then
		stamCore.origMod = nil
		stamCore.origChar = nil
		stamCore.statsApplied = false
	end
	stamCore.captureOrig(mod)
	local roleCfg = stamCore.activeRoleCfg()
	if roleCfg and roleCfg.on then
		local effMax = roleCfg.max
		local effMin = roleCfg.min
		local effLoss = roleCfg.loss
		local effGain = roleCfg.gain
		local effSprint = roleCfg.sprint
		mod.StaminaLoss = effLoss
		mod.StaminaGain = effGain
		mod.MinStamina = effMin
		mod.MaxStamina = effMax
		if type(effSprint) == "number" and effSprint > 0 then
			local mult = stamCore.calcSprintMult(mod)
			local targetCur = effSprint * mult
			local prevCur = mod.CurrentSprintSpeed or mod.SprintSpeed
			mod.SprintSpeed = effSprint
			mod.CurrentSprintSpeed = targetCur
			if prevCur ~= targetCur and mod.IsSprinting == true then
				pcall(function() mod:Resync() end)
			end
		end
		stamCore.statsApplied = true
	elseif stamCore.statsApplied then
		stamCore.restoreStatsOnly(mod)
	end
	mod.StaminaLossDisabled = stamCore.val.inf
	if stamCore.val.inf then
		local capMax = tonumber(mod.MaxStamina) or (roleCfg and roleCfg.on and roleCfg.max) or 100
		mod.Stamina = capMax
		if mod.__staminaChangedEvent then
			local now = tick()
			if mod.Stamina ~= stamCore.fire.v or now - stamCore.fire.t >= 0.25 then
				stamCore.fire.v, stamCore.fire.t = mod.Stamina, now
				pcall(function() mod.__staminaChangedEvent:Fire(capMax) end)
			end
		end
	end
end
function stamCore.stop()
	for _, c in ipairs(stamCore.conns) do pcall(function() c:Disconnect() end) end
	stamCore.conns = {}
	stamCore.neg = nil
	stamCore.run = false
	stamCore.restoreMod()
end
function stamCore.start()
	if stamCore.run then return end
	stamCore.run = true
	table.insert(stamCore.conns, runService.Stepped:Connect(function()
		if stamCore.guard() then return end
		local mod = stamCore.mod()
		if mod and mod.DefaultsSet then stamCore.apply(mod) end
	end))
	table.insert(stamCore.conns, runService.Heartbeat:Connect(function(delta)
		if stamCore.guard() then stamCore.neg = nil return end
		local activeCfg = stamCore.activeRoleCfg()
		if not (activeCfg and activeCfg.on) or stamCore.val.inf or activeCfg.min >= 0 then
			stamCore.neg = nil
			return
		end
		local mod = stamCore.mod()
		if not (mod and mod.DefaultsSet) or type(mod.Stamina) ~= "number" then return end
		local st = mod.Stamina
		if st > 0 then
			stamCore.neg = st
			return
		end
		local ch = localPlayer.Character
		local hu = ch and ch:FindFirstChildOfClass("Humanoid")
		local moving = hu ~= nil and hu.MoveDirection.Magnitude > 0.05
		local isSpr = (mod.IsSprinting == true) and moving
		local nv = stamCore.neg or 0
		if nv > 0 then nv = 0 end
		if isSpr then
			nv = nv - activeCfg.loss * (delta or 0.0166666666666667)
		else
			nv = nv + activeCfg.gain * (delta or 0.0166666666666667)
		end
		nv = math.clamp(nv, activeCfg.min, activeCfg.max)
		mod.Stamina = nv
		if mod.__staminaChangedEvent then
			pcall(function() mod.__staminaChangedEvent:Fire(nv) end)
		end
		stamCore.neg = nv
	end))
end
function stamCore.poke()
	if not stamCore.val.inf then
		pcall(function()
			local mod = stamCore.mod()
			if mod then mod.StaminaLossDisabled = false end
		end)
	end
	local roleCfg = stamCore.activeRoleCfg()
	if not (roleCfg and roleCfg.on) and stamCore.statsApplied then
		stamCore.restoreStatsOnly()
	end
	if not stamCore.run then
		return
	end
	if stamCore.guard() then return end
	local mod = stamCore.mod()
	if mod and mod.DefaultsSet then stamCore.apply(mod) end
end
function stamCore.syncLoop()
	local want = (stamCore.val.inf == true) or (stamCore.surv.on == true) or (stamCore.killer.on == true)
	if want then
		if not stamCore.run then
			stamCore.start()
		end
		stamCore.poke()
	else
		if stamCore.run then
			stamCore.stop()
		else
			stamCore.restoreMod()
		end
	end
end
function stamCore.resetDefaults()
	stamCore.val.inf = false
	stamCore.surv.on, stamCore.surv.max, stamCore.surv.min, stamCore.surv.loss, stamCore.surv.gain, stamCore.surv.sprint = false, 100, 0, 10, 20, 26
	stamCore.killer.on, stamCore.killer.max, stamCore.killer.min, stamCore.killer.loss, stamCore.killer.gain, stamCore.killer.sprint = false, 110, 0, 9.5, 21, 28
	stamCore.mgmt.on = false
	stamCore.mgmt.pct = 10
	stamCore.mgmtStop()
	stamCore.noPenStop()
	stamCore.viewStop()
	stamCore.stop()
	pcall(function()
		local prevBoot = uiBoot
		uiBoot = true
		local mapUi = {
			StamInf = false, StamView = false, StamNoPen = false, StamMgOn = false, StamMgPct = "10",
			StamCtl = false, StamSprint = "26", StamGain = "20", StamLoss = "10", StamMax = "100", StamMin = "0",
			StamKCtl = false, StamKSprint = "28", StamKGain = "21", StamKLoss = "9.5", StamKMax = "110", StamKMin = "0",
		}
		for k, val in pairs(mapUi) do
			local ctrl = CFG_UI and CFG_UI[k]
			if ctrl and ctrl.SetValue then
				pcall(function() ctrl:SetValue(val) end)
			elseif ctrl and ctrl.Set then
				pcall(function() ctrl:Set(val) end)
			end
		end
		uiBoot = prevBoot
	end)
end
function stamCore.viewStop()
	if stamCore.view.conn then pcall(function() stamCore.view.conn:Disconnect() end) stamCore.view.conn = nil end
	if stamCore.view.dragConns then
		for i = #stamCore.view.dragConns, 1, -1 do
			local dc = stamCore.view.dragConns[i]
			stamCore.view.dragConns[i] = nil
			pcall(function() dc:Disconnect() end)
		end
	end
	if stamCore.view.gui then pcall(function() stamCore.view.gui:Destroy() end) stamCore.view.gui = nil stamCore.view.lbl = nil stamCore.view.fill = nil stamCore.view.txt = nil end
	stamCore.view.lastV, stamCore.view.lastM = nil, nil
	stamCore.view.sim = nil
end
function stamCore.survivorWithin(root, range)
	local now = os.clock()
	local cache = stamCore._survNear
	if cache and now - cache.t < 0.25 then
		return cache.v
	end
	local found = false
	local pf = workspaceService:FindFirstChild("Players")
	local folder = pf and pf:FindFirstChild("Survivors")
	if folder and root then
		for _, survivor in ipairs(folder:GetChildren()) do
			local sRoot = survivor:FindFirstChild("HumanoidRootPart")
			if sRoot and (sRoot.Position - root.Position).Magnitude <= range then
				found = true
				break
			end
		end
	end
	stamCore._survNear = { t = now, v = found }
	return found
end
function stamCore.viewStart()
	if stamCore.view.conn then return end
	local gui = Instance.new("ScreenGui")
	gui.Name = "CSStaminaView"
	gui.ResetOnSpawn = false
	gui.IgnoreGuiInset = true
	gui.DisplayOrder = 520
	gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(0, 210, 0, 34)
	lbl.AnchorPoint = Vector2.new(0.5, 0.5)
	lbl.Position = stamCore.view.pos or UDim2.new(0.5, 0, 0.82, 0)
	lbl.BackgroundTransparency = 0.1
	lbl.BackgroundColor3 = Color3.fromRGB(12, 12, 16)
	lbl.Text = ""
	lbl.Active = true
	lbl.ClipsDescendants = true
	lbl.Visible = false
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(1, 0)
	corner.Parent = lbl
	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(70, 70, 86)
	stroke.Thickness = 1.5
	stroke.Parent = lbl
	local fill = Instance.new("Frame")
	fill.Name = "Fill"
	fill.Size = UDim2.new(1, 0, 1, 0)
	fill.BackgroundColor3 = Color3.fromRGB(90, 255, 130)
	fill.BackgroundTransparency = 0.55
	fill.BorderSizePixel = 0
	fill.ZIndex = 1
	fill.Parent = lbl
	local fillCorner = Instance.new("UICorner")
	fillCorner.CornerRadius = UDim.new(1, 0)
	fillCorner.Parent = fill
	local tag = Instance.new("TextLabel")
	tag.BackgroundTransparency = 1
	tag.Size = UDim2.new(0, 70, 1, 0)
	tag.Position = UDim2.new(0, 14, 0, 0)
	tag.Font = Enum.Font.GothamMedium
	tag.TextSize = 11
	tag.TextXAlignment = Enum.TextXAlignment.Left
	tag.TextColor3 = Color3.fromRGB(235, 235, 245)
	tag.Text = "STAMINA"
	tag.ZIndex = 2
	tag.Parent = lbl
	local txt = Instance.new("TextLabel")
	txt.BackgroundTransparency = 1
	txt.Size = UDim2.new(0, 90, 1, 0)
	txt.Position = UDim2.new(1, -104, 0, 0)
	txt.Font = Enum.Font.GothamBold
	txt.TextSize = 16
	txt.TextXAlignment = Enum.TextXAlignment.Right
	txt.TextColor3 = Color3.fromRGB(255, 255, 255)
	txt.Text = "..."
	txt.ZIndex = 2
	txt.Parent = lbl
	lbl.Parent = gui
	stamCore.view.gui, stamCore.view.lbl = gui, lbl
	stamCore.view.fill, stamCore.view.txt = fill, txt
	local vDrag, vDragInput, vStart, vPos0 = false, nil, nil, nil
	stamCore.view.dragConns[#stamCore.view.dragConns + 1] = lbl.InputBegan:Connect(function(inp)
		if vDrag then return end
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			vDrag = true
			vDragInput = inp
			vStart = inp.Position
			vPos0 = lbl.Position
			local endC
			endC = inp.Changed:Connect(function()
				if inp == vDragInput and (inp.UserInputState == Enum.UserInputState.End or inp.UserInputState == Enum.UserInputState.Cancel) then
					endC:Disconnect()
					vDrag = false
					vDragInput = nil
					stamCore.view.pos = lbl.Position
				end
			end)
		end
	end)
	stamCore.view.dragConns[#stamCore.view.dragConns + 1] = userInputService.InputChanged:Connect(function(inp)
		if vDrag and vDragInput and vStart and vPos0 and ((vDragInput.UserInputType == Enum.UserInputType.Touch and inp == vDragInput) or (vDragInput.UserInputType == Enum.UserInputType.MouseButton1 and inp.UserInputType == Enum.UserInputType.MouseMovement)) then
			local cam = workspaceService.CurrentCamera
			local vp = cam and cam.ViewportSize or Vector2.new(1920, 1080)
			local d = inp.Position - vStart
			local nx = math.clamp((vPos0.X.Scale * vp.X + vPos0.X.Offset + d.X) / math.max(1, vp.X), 0.05, 0.95)
			local ny = math.clamp((vPos0.Y.Scale * vp.Y + vPos0.Y.Offset + d.Y) / math.max(1, vp.Y), 0.05, 0.95)
			lbl.Position = UDim2.new(nx, 0, ny, 0)
		end
	end)
	stamCore.view.conn = runService.Heartbeat:Connect(function(dt)
		local lb = stamCore.view.lbl
		if not lb then return end
		if stamCore.guard() then
			if lb.Visible then lb.Visible = false end
			return
		end
		local mod = stamCore.mod()
		if not (mod and mod.DefaultsSet and type(mod.Stamina) == "number" and type(mod.MaxStamina) == "number") or mod.MaxStamina <= 0 then
			if lb.Visible then lb.Visible = false end
			return
		end
		local m = math.floor(mod.MaxStamina)
		local v
		if stamCore.val.inf then
			local sv = stamCore.view.sim
			if not sv then
				sv = { v = mod.Stamina, pen = false, tur = 0, wasSpr = false }
				stamCore.view.sim = sv
			end
			local ch = localPlayer.Character
			local root = (stamCore._cachedRoot and stamCore._cachedRoot.Parent == ch and stamCore._cachedRoot) or (ch and ch:FindFirstChild("HumanoidRootPart"))
			stamCore._cachedRoot = root
			local isK = ch and ch.Parent and ch.Parent.Name == "Killers"
			local sLoss = tonumber(mod.StaminaLoss) or (isK and 9.5 or 10)
			local sGain = tonumber(mod.StaminaGain) or (isK and 21 or 20)
			if root then
				local linVel = root.AssemblyLinearVelocity
				local flatVelMag = Vector3.new(linVel.X, 0, linVel.Z).Magnitude
				local hum = stamCore._cachedHum
				local moveDirMag = hum and hum.MoveDirection.Magnitude or 0
				local moving = flatVelMag > 0.5 or moveDirMag > 0.1
				local sprinting = mod.IsSprinting == true
				local isSpr = sprinting and moving and (not sv.pen)
				if isSpr and isK and not stamCore.survivorWithin(root, 85) then
					isSpr = false
				end
				if isSpr then
					sv.tur = math.clamp((sv.tur or 0) + dt * 0.05, 0.2, 3)
					sv.v = math.clamp(sv.v - sLoss * dt, 0, m)
					if sv.v <= 0 then
						sv.v = 0
						sv.pen = true
						sv.tur = 2
					end
				else
					if sv.wasSpr and not sv.pen then
						sv.tur = math.max(sv.tur or 0, 0.11)
					end
					sv.tur = math.clamp((sv.tur or 0) - dt, 0, 3)
					if sv.pen then
						if sv.tur <= 0 then
							sv.pen = false
						end
					elseif sv.tur <= 0 then
						sv.v = math.clamp(sv.v + sGain * dt, 0, m)
					end
				end
				sv.wasSpr = isSpr
			end
			v = math.floor(sv.v)
		else
			stamCore.view.sim = nil
			v = math.floor(mod.Stamina)
		end
		if v ~= stamCore.view.lastV or m ~= stamCore.view.lastM then
			stamCore.view.lastV, stamCore.view.lastM = v, m
			stamCore.view.txt.Text = string.format("%d/%d", v, m)
			local r = v / m
			local col
			if r > 0.6 then col = Color3.fromRGB(90, 255, 130)
			elseif r > 0.25 then col = Color3.fromRGB(255, 210, 80)
			else col = Color3.fromRGB(255, 80, 80) end
			stamCore.view.fill.Size = UDim2.new(math.clamp(r, 0, 1), 0, 1, 0)
			stamCore.view.fill.BackgroundColor3 = col
		end
		if not lb.Visible then lb.Visible = true end
	end)
end
function stamCore.noPenStop()
	if stamCore.noPenConn then
		pcall(function() stamCore.noPenConn:Disconnect() end)
		stamCore.noPenConn = nil
	end
end
function stamCore.noPenStart()
	if stamCore.noPenConn then return end
	stamCore.noPenConn = runService.Heartbeat:Connect(function()
		local mod = stamCore.mod()
		if not mod then return end
		if type(mod.timeUntilStaminaRecovers) == "number" and mod.timeUntilStaminaRecovers > 0 then
			mod.timeUntilStaminaRecovers = 0
		end
	end)
end
function stamCore.stopSprintNow(mod)
	if not mod or mod.IsSprinting ~= true then return end
	mod.IsSprinting = false
	local sEv = rawget(mod, "__sprintedEvent")
	if typeof(sEv) == "Instance" and sEv:IsA("BindableEvent") then
		pcall(function() sEv:Fire(false) end)
	elseif type(mod.Toggle) == "function" then
		pcall(function() mod:Toggle(false) end)
	end
	if type(mod.timeUntilStaminaRecovers) == "number" then
		if mod.timeUntilStaminaRecovers > 0.1 then
			mod.timeUntilStaminaRecovers = math.clamp(mod.timeUntilStaminaRecovers + 0.1, 0, 2)
		else
			mod.timeUntilStaminaRecovers = 0.1
		end
	end
	local rEv = rawget(mod, "__timeUntilStaminaRecovers")
	if typeof(rEv) == "Instance" and rEv:IsA("BindableEvent") then
		pcall(function() rEv:Fire() end)
	end
	local mb = rawget(mod, "MobileButton")
	if typeof(mb) == "Instance" and mb:IsA("ImageButton") then
		pcall(function() mb.ImageColor3 = Color3.new(1, 1, 1) end)
	end
end
function stamCore.mgmtStop()
	if stamCore.mgmt.conn then pcall(function() stamCore.mgmt.conn:Disconnect() end) stamCore.mgmt.conn = nil end
	if stamCore.mgmt.charConn then pcall(function() stamCore.mgmt.charConn:Disconnect() end) stamCore.mgmt.charConn = nil end
	stamCore.mgmt.locked = false
	pcall(function()
		local mod = stamCore.mod()
		if mod then mod.BindsEnabled = true end
	end)
end
function stamCore.mgmtStart()
	if stamCore.mgmt.conn then return end
	stamCore.mgmt.locked = false
	if not stamCore.mgmt.charConn then
		stamCore.mgmt.charConn = localPlayer.CharacterAdded:Connect(function(ch)
			if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not stamCore.mgmt.on then return end
			stamCore.mgmt.locked = false
			stamCore.memo.m, stamCore.memo.t = nil, 0
			pcall(function()
				local mod = stamCore.mod()
				if mod then mod.BindsEnabled = true end
			end)
			task.delay(0.5, function()
				if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not stamCore.mgmt.on or localPlayer.Character ~= ch then return end
				stamCore.mgmt.locked = false
				pcall(function()
					local mod = stamCore.mod()
					if mod then mod.BindsEnabled = true end
				end)
			end)
		end)
	end
	stamCore.mgmt.conn = runService.Heartbeat:Connect(function()
		if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or not stamCore.mgmt.on then
			stamCore.mgmtStop()
			return
		end
		local mod = stamCore.mod()
		if stamCore.guard() then
			if stamCore.mgmt.locked then
				stamCore.mgmt.locked = false
				if mod then mod.BindsEnabled = true end
			end
			return
		end
		if not (mod and mod.DefaultsSet and type(mod.Stamina) == "number" and type(mod.MaxStamina) == "number") or mod.MaxStamina <= 0 then return end
		local below = (mod.Stamina / mod.MaxStamina) * 100 < stamCore.mgmt.pct
		if below then
			if not stamCore.mgmt.locked then
				stamCore.mgmt.locked = true
				mod.BindsEnabled = false
				stamCore.stopSprintNow(mod)
			else
				if mod.BindsEnabled ~= false then
					mod.BindsEnabled = false
				end
				if mod.IsSprinting == true then
					stamCore.stopSprintNow(mod)
				end
			end
		elseif stamCore.mgmt.locked then
			stamCore.mgmt.locked = false
			mod.BindsEnabled = true
		end
	end)
end
local stamCoreTabbox = staminaTab:AddLeftTabbox("Stamina - Core & HUD")
local stamCoreSec = stamCoreTabbox:AddTab("Stamina")
local stamMgmtSec = stamCoreTabbox:AddTab("Sprint")
CFG_UI["StamInf"] = stamCoreSec:AddToggle("StamInf", {
  Text = "Infinite Stamina",
  Default = false,
  Callback = function(v)
    stamCore.val.inf = v and true or false
    if not uiBoot then
      stamCore.syncLoop()
      pcall(function() windUI:Notify({ Title = "Stamina", Content = stamCore.val.inf and "infinite stamina on" or "infinite stamina off", Duration = 3, Icon = "infinity" }) end)
    end
  end,
})
CFG_UI["StamView"] = stamCoreSec:AddToggle("StamView", {
  Text = "Legit Stamina View",
  Default = false,
  Callback = function(v)
    if uiBoot then return end
    if v then stamCore.viewStart() else stamCore.viewStop() end
  end,
})
CFG_UI["StamNoPen"] = stamCoreSec:AddToggle("StamNoPen", {
  Text = "No Stamina Penalty",
  Default = false,
  Callback = function(v)
    if v then stamCore.noPenStart() else stamCore.noPenStop() end
  end,
})
CFG_UI["StamMgOn"] = stamMgmtSec:AddToggle("StamMgOn", {
  Text = "Sprint Management",
  Default = false,
  Callback = function(v)
    if uiBoot then return end
    stamCore.mgmt.on = v and true or false
    if v then stamCore.mgmtStart() else stamCore.mgmtStop() end
    pcall(function() windUI:Notify({ Title = "Stamina", Content = v and ("management on (" .. stamCore.mgmt.pct .. "%)") or "management off", Duration = 3, Icon = "gauge" }) end)
  end,
})
CFG_UI["StamMgPct"] = stamMgmtSec:AddInput("StamMgPct", {
  Text = "Disable Sprint at %",
  Default = "10",
  Placeholder = "10",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.mgmt.pct = num
      if not uiBoot then pcall(function() windUI:Notify({ Title = "Stamina", Content = "threshold: " .. num .. "%", Duration = 3, Icon = "gauge" }) end) end
    end
  end,
})
local stamRoleTabbox = staminaTab:AddLeftTabbox("Role Stamina")
local stamSurvSec = stamRoleTabbox:AddTab("Survivor")
local stamKillerSec = stamRoleTabbox:AddTab("Killer")
CFG_UI["StamCtl"] = stamSurvSec:AddToggle("StamCtl", {
  Text = "Survivor Stamina Control",
  Default = false,
  Callback = function(v)
    stamCore.surv.on = v and true or false
    if not uiBoot then
      stamCore.syncLoop()
      pcall(function() windUI:Notify({ Title = "Survivor Stamina", Content = stamCore.surv.on and "control on" or "control off", Duration = 3, Icon = "shield" }) end)
    end
  end,
})
CFG_UI["StamSprint"] = stamSurvSec:AddInput("StamSprint", {
  Text = "Survivor Sprint Speed",
  Default = "26",
  Placeholder = "26",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.surv.sprint = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Survivor Stamina", Content = "speed: " .. num, Duration = 3, Icon = "bird" }) end)
      end
    end
  end,
})
CFG_UI["StamGain"] = stamSurvSec:AddInput("StamGain", {
  Text = "Survivor Stamina Gain",
  Default = "20",
  Placeholder = "20",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.surv.gain = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Survivor Stamina", Content = "gain: " .. num, Duration = 3, Icon = "trending-up" }) end)
      end
    end
  end,
})
CFG_UI["StamLoss"] = stamSurvSec:AddInput("StamLoss", {
  Text = "Survivor Stamina Loss",
  Default = "10",
  Placeholder = "10",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.surv.loss = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Survivor Stamina", Content = "loss: " .. num, Duration = 3, Icon = "trending-down" }) end)
      end
    end
  end,
})
CFG_UI["StamMax"] = stamSurvSec:AddInput("StamMax", {
  Text = "Survivor Max Stamina",
  Default = "100",
  Placeholder = "100",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.surv.max = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Survivor Stamina", Content = "max: " .. num, Duration = 3, Icon = "zap" }) end)
      end
    end
  end,
})
CFG_UI["StamMin"] = stamSurvSec:AddInput("StamMin", {
  Text = "Survivor Min Stamina",
  Default = "0",
  Placeholder = "-100",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.surv.min = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Survivor Stamina", Content = "min: " .. num, Duration = 3, Icon = "minus" }) end)
      end
    end
  end,
})
CFG_UI["StamKCtl"] = stamKillerSec:AddToggle("StamKCtl", {
  Text = "Killer Stamina Control",
  Default = false,
  Callback = function(v)
    stamCore.killer.on = v and true or false
    if not uiBoot then
      stamCore.syncLoop()
      pcall(function() windUI:Notify({ Title = "Killer Stamina", Content = stamCore.killer.on and "control on" or "control off", Duration = 3, Icon = "crosshair" }) end)
    end
  end,
})
CFG_UI["StamKSprint"] = stamKillerSec:AddInput("StamKSprint", {
  Text = "Killer Sprint Speed",
  Default = "28",
  Placeholder = "28",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.killer.sprint = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Killer Stamina", Content = "speed: " .. num, Duration = 3, Icon = "bird" }) end)
      end
    end
  end,
})
CFG_UI["StamKGain"] = stamKillerSec:AddInput("StamKGain", {
  Text = "Killer Stamina Gain",
  Default = "21",
  Placeholder = "21",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.killer.gain = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Killer Stamina", Content = "gain: " .. num, Duration = 3, Icon = "trending-up" }) end)
      end
    end
  end,
})
CFG_UI["StamKLoss"] = stamKillerSec:AddInput("StamKLoss", {
  Text = "Killer Stamina Loss",
  Default = "9.5",
  Placeholder = "9.5",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.killer.loss = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Killer Stamina", Content = "loss: " .. num, Duration = 3, Icon = "trending-down" }) end)
      end
    end
  end,
})
CFG_UI["StamKMax"] = stamKillerSec:AddInput("StamKMax", {
  Text = "Killer Max Stamina",
  Default = "110",
  Placeholder = "110",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.killer.max = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Killer Stamina", Content = "max: " .. num, Duration = 3, Icon = "zap" }) end)
      end
    end
  end,
})
CFG_UI["StamKMin"] = stamKillerSec:AddInput("StamKMin", {
  Text = "Killer Min Stamina",
  Default = "0",
  Placeholder = "-100",
  ClearTextOnFocus = false,
  Finished = true,
  Callback = function(val)
    local num = tonumber(val)
    if num then
      stamCore.killer.min = num
      if not uiBoot then
        stamCore.poke()
        pcall(function() windUI:Notify({ Title = "Killer Stamina", Content = "min: " .. num, Duration = 3, Icon = "minus" }) end)
      end
    end
  end,
})
CFG_UI["StamReset"] = stamCoreSec:AddButton({
  Text = "Reset All Stamina to Defaults",
  Func = function()
    stamCore.resetDefaults()
    pcall(function()
      windUI:Notify({ Title = "Stamina", Content = "back to defaults - all off, numbers reset", Duration = 4, Icon = "rotate-ccw" })
    end)
  end,
})
		-- [A742j] NUT-NOI-AUTOBLOCK (tap-mobile-toggle + status-2-chieu: xanh=ON / do=OFF | drag-nho-vi-tri | chan-double-fire)
local genA743
do
  local okA743, modA743 = pcall(function()
    local RunA = game:GetService("RunService")
    local RSA = game:GetService("ReplicatedStorage")
    local LPA = game:GetService("Players").LocalPlayer
    -- A743 GEN HELPERS (minigames) - Flow n-1 / Lock frame-exact / Connect mates / Gear ESP
    -- luat: chi duong-input that cua game | Heartbeat+accumulator | ESP tu ha 3s khi co ban
    local mod = {
      flow = { on = false }, lock = { on = false }, conn = { on = false },
      gear = { on = false }, gearSolve = { on = v2.get("a743mGearSolve", false) and true or false },
      flowMin = math.clamp(tonumber(v2.get("a743mFlowMin", 2.0)) or 2.0, 1.0, 10.0),
      flowMax = math.clamp(tonumber(v2.get("a743mFlowMax", 5.0)) or 5.0, 1.0, 10.0),
      pace = 0.15, jit = 0.2,
    }
    local active = {}
    local hlogC, logL = {}, {}
    local function paced()
      local base = tonumber(mod.pace) or 0.15
      local j = tonumber(mod.jit) or 0
      local d = base * (1 - j + math.random() * 2 * j)
      if d < 0.03 then d = 0.03 end
      return d
    end
    local function moduleOf(name)
      local sys = RSA:FindFirstChild("Systems")
      local ply = sys and sys:FindFirstChild("Player")
      local gam = ply and ply:FindFirstChild("Game")
      local mgFolder = gam and gam:FindFirstChild("Minigames")
      if not mgFolder then
        pcall(function()
          mgFolder = RSA:WaitForChild("Systems", 5):WaitForChild("Player", 5):WaitForChild("Game", 5):WaitForChild("Minigames", 5)
        end)
      end
      local m = mgFolder and (mgFolder:FindFirstChild(name) or mgFolder:WaitForChild(name, 5))
      if not m then return nil end
      local okR, mm = pcall(require, m)
      if okR and type(mm) == "table" then return mm end
      return nil
    end
    local function classValues(mm)
      if type(mm) ~= "table" then return nil end
      for k in pairs(mm) do
        if tostring(k):find("ClassValues") then
          local cls = mm[k]
          if type(cls) == "table" and type(cls.Start) == "function" then return cls end
        end
      end
      return nil
    end
    local origStarts = {}
    local function hookStart(cls, onSession)
      local cur = cls.Start
      if not origStarts[cls] then origStarts[cls] = cur end
      cls.Start = function(...)
        local a = { ... }
        local rets = { cur(table.unpack(a)) }
        for _, v in ipairs(a) do
          if type(v) == "table" and (type(v.Network) == "table" or v.__input ~= nil or v.__renderer ~= nil) then
            local ses = v
            task.spawn(function()
              active[ses] = true
              pcall(onSession, ses)
              active[ses] = nil
            end)
            break
          end
        end
        return table.unpack(rets)
      end
    end
    mod.restoreHooks = function()
      for cls, orig in pairs(origStarts) do
        pcall(function() cls.Start = orig end)
      end
      origStarts = {}
    end
    do -- FLOW: tu giai n-1 cap (BFS gon + DFS du bi) - owner keo cu chot
      local cls = classValues(moduleOf("FlowClientMinigame"))
      if cls then hookStart(cls, function(ses)
        if not mod.flow.on then return end
        local b, inp, rd
        for _ = 1, 28 do
          inp = ses.__input
          rd = ses.__renderer
          b = inp and inp.Board
          if b and rd and not inp.Ended
            and type(b.Size) == "number" and b.Size > 0
            and type(b.Pairs) == "table" and next(b.Pairs) ~= nil
            and type(b.Paths) == "table" and type(b.Position) == "table" then
            break
          end
          task.wait(0.25)
        end
        if not (b and rd and inp and not inp.Ended and type(b.Pairs) == "table" and next(b.Pairs) ~= nil) then return end
        local solveStartT = os.clock()
        task.wait(0.45)
        if inp.Ended or not mod.flow.on then return end
        local s = b.Size
        local function rc(c) return math.ceil(c / s), (c - 1) % s + 1 end
        local function pairDist(i)
          local pr = b.Pairs[i]
          if type(pr) ~= "table" then return 999 end
          return math.abs(math.ceil(pr[1] / s) - math.ceil(pr[2] / s)) + math.abs((pr[1] - 1) % s - (pr[2] - 1) % s)
        end
        local maxI = 0
        for i in pairs(b.Pairs) do
          if i > maxI then maxI = i end
        end
        for i = 1, maxI do
          if type(b.Paths[i]) ~= "table" then b.Paths[i] = {} end
        end
        local endpointOwner = {}
        for i, pr in pairs(b.Pairs) do
          if type(pr) == "table" and pr[1] and pr[2] then
            endpointOwner[pr[1]] = i
            endpointOwner[pr[2]] = i
          end
        end
        local tran, co = {}, {}
        for i, pr in pairs(b.Pairs) do
          if type(pr) == "table" and pr[1] and pr[2] then
            local pp = b.Paths[i]
            if type(pp) == "table" and #pp >= 2 and pp[1] == pr[1] and pp[#pp] == pr[2] then
              co[#co + 1] = i
            else
              tran[#tran + 1] = i
            end
          end
        end
        table.sort(tran)
        if #tran == 0 then return end
        local bestI, bestD
        for _, i in ipairs(tran) do
          local d = pairDist(i)
          if not bestD or d < bestD then
            bestD, bestI = d, i
          end
        end
        local function mutatePath(i2, pts)
          local tgt = b.Paths[i2]
          if type(tgt) ~= "table" then
            tgt = {}
            b.Paths[i2] = tgt
          end
          for j = #tgt, 1, -1 do
            tgt[j] = nil
          end
          for j, v in ipairs(pts) do
            tgt[j] = v
          end
        end
        for _, i in ipairs(tran) do
          local oldP = b.Paths[i]
          if type(oldP) == "table" then
            for _, cc in ipairs(oldP) do
              b.Position[cc] = nil
              if type(b.Owner) == "table" then b.Owner[cc] = nil end
            end
          end
          mutatePath(i, {})
        end
        for cc, ow in pairs(b.Owner or {}) do
          local isDone = false
          for _, ci in ipairs(co) do
            if ci == ow then isDone = true break end
          end
          if not isDone then
            b.Owner[cc] = nil
            b.Position[cc] = nil
          end
        end
        local used = {}
        for _, i in ipairs(co) do
          local pp = b.Paths[i]
          if type(pp) == "table" then
            for _, cc in ipairs(pp) do
              used[cc] = true
            end
          end
        end
        local prs = {}
        for _, i in ipairs(tran) do
          if i ~= bestI then prs[#prs + 1] = i end
        end
        table.sort(prs, function(iA, iB)
          local dA, dB = pairDist(iA), pairDist(iB)
          if dA ~= dB then return dA < dB end
          return iA < iB
        end)
        local solveOrder = table.clone(prs)
        solveOrder[#solveOrder + 1] = bestI
        local nbrCache = {}
        for c = 1, s * s do
          local r, co2 = rc(c)
          local t = {}
          if r > 1 then t[#t + 1] = c - s end
          if r < s then t[#t + 1] = c + s end
          if co2 > 1 then t[#t + 1] = c - 1 end
          if co2 < s then t[#t + 1] = c + 1 end
          nbrCache[c] = t
        end
        local function canStep(nx, i2)
          return (not used[nx]) and (endpointOwner[nx] == nil or endpointOwner[nx] == i2)
        end
        local function reachable(a2, z2, i2)
          if a2 == z2 then return true end
          local seen = { [a2] = true }
          local q = { a2 }
          local head = 1
          while head <= #q do
            local cur = q[head]
            head += 1
            for _, nx in ipairs(nbrCache[cur]) do
              if not seen[nx] and canStep(nx, i2) then
                if nx == z2 then return true end
                seen[nx] = true
                q[#q + 1] = nx
              end
            end
          end
          return false
        end
        local function allRemainingReachable(fromK)
          for k2 = fromK, #solveOrder do
            local idx2 = solveOrder[k2]
            local p2 = b.Pairs[idx2]
            if not reachable(p2[1], p2[2], idx2) then
              return false
            end
          end
          return true
        end
        local function commit(i2, snap)
          mutatePath(i2, snap)
          for j, cc in ipairs(snap) do
            used[cc] = true
            b.Position[cc] = j
            if type(b.Owner) == "table" then b.Owner[cc] = i2 end
          end
        end
        local function uncommit(i2, snap)
          mutatePath(i2, {})
          for _, cc in ipairs(snap) do
            used[cc] = nil
            b.Position[cc] = nil
            if type(b.Owner) == "table" then b.Owner[cc] = nil end
          end
        end
        local success = false
        local nodes = 0
        local allowSelfTouch = false
        local function isChordless(nx, cur, z2, onp)
          if allowSelfTouch or nx == z2 then return true end
          for _, nb in ipairs(nbrCache[nx]) do
            if nb ~= cur and onp[nb] then
              return false
            end
          end
          return true
        end
        local function bt(k)
          if success then return end
          if k > #solveOrder then success = true return end
          local i2 = solveOrder[k]
          local pr = b.Pairs[i2]
          local a2, z2 = pr[1], pr[2]
          local bpath
          do
            local prev = { [a2] = 0 }
            local q = { a2 }
            local head = 1
            while head <= #q and not prev[z2] do
              local cur = q[head]
              head += 1
              for _, nx in ipairs(nbrCache[cur]) do
                if not prev[nx] and canStep(nx, i2) then
                  prev[nx] = cur
                  q[#q + 1] = nx
                end
              end
            end
            if prev[z2] then
              local rev = {}
              local cur = z2
              while cur ~= 0 do
                rev[#rev + 1] = cur
                cur = prev[cur]
              end
              bpath = {}
              for j = #rev, 1, -1 do bpath[j] = rev[#rev - j + 1] end
            end
          end
          if bpath then
            commit(i2, bpath)
            if allRemainingReachable(k + 1) then
              bt(k + 1)
            end
            if not success then
              uncommit(i2, bpath)
            end
          end
          if success then return end
          local rz, cz = rc(z2)
          local onp = { [a2] = true }
          local cells = { a2 }
          local function cmpNbr(p, q)
            local rp, cp = rc(p)
            local rq, cq = rc(q)
            return (math.abs(rp - rz) + math.abs(cp - cz)) < (math.abs(rq - rz) + math.abs(cq - cz))
          end
          local function dfs(c)
            nodes += 1
            if nodes > 45000 or success or inp.Ended or not mod.flow.on then return end
            if nodes % 600 == 0 then
              task.wait()
              if inp.Ended or not mod.flow.on then return end
            end
            if c == z2 then
              local snap = table.clone(cells)
              commit(i2, snap)
              if allRemainingReachable(k + 1) then
                bt(k + 1)
              end
              if not success then
                uncommit(i2, snap)
              end
              return
            end
            local nbrs = table.clone(nbrCache[c])
            table.sort(nbrs, cmpNbr)
            for _, nx in ipairs(nbrs) do
              if not onp[nx] and canStep(nx, i2) and isChordless(nx, c, z2, onp) then
                onp[nx] = true
                cells[#cells + 1] = nx
                dfs(nx)
                cells[#cells] = nil
                onp[nx] = nil
                if nodes > 45000 or success or inp.Ended or not mod.flow.on then return end
              end
            end
          end
          dfs(a2)
          return success
        end
        bt(1)
        if not success and not inp.Ended and mod.flow.on then
          nodes = 0
          allowSelfTouch = true
          bt(1)
        end
        if not success then
          return
        end
        local solvedSnap = {}
        for _, idx in ipairs(solveOrder) do
          solvedSnap[idx] = table.clone(b.Paths[idx] or {})
          uncommit(idx, solvedSnap[idx])
        end
        if type(b.__rebuild) == "function" then pcall(function() return b:__rebuild() end) end
        if type(rd) == "table" and type(rd.Render) == "function" then
          pcall(function() return rd:Render() end)
        end
        local lo = math.clamp(math.min(tonumber(mod.flowMin) or 2.0, tonumber(mod.flowMax) or 5.0), 1.0, 10.0)
        local hi = math.clamp(math.max(tonumber(mod.flowMin) or 2.0, tonumber(mod.flowMax) or 5.0), 1.0, 10.0)
        local totalWait = lo + math.random() * (hi - lo)
        local remWait = math.max(0.15, totalWait - (os.clock() - solveStartT))
        local stepWait = math.max(0.05, remWait / math.max(1, #solveOrder))
        for k, idx in ipairs(solveOrder) do
          task.wait(stepWait)
          if not __PLUS_GEN_ALIVE or _G.__CS_KILLED or inp.Ended or not mod.flow.on then return end
          local snap = solvedSnap[idx]
          if k == #solveOrder then
            inp.Dragging = nil
            for _, i2 in ipairs(solveOrder) do
              local oldP = b.Paths[i2]
              if type(oldP) == "table" then
                for _, cc in ipairs(oldP) do
                  b.Position[cc] = nil
                  if type(b.Owner) == "table" then b.Owner[cc] = nil end
                end
              end
              mutatePath(i2, {})
            end
            for cc, ow in pairs(b.Owner or {}) do
              local keep = false
              for _, ci in ipairs(co) do
                if ci == ow then keep = true break end
              end
              if not keep then
                b.Owner[cc] = nil
                b.Position[cc] = nil
              end
            end
            for _, i2 in ipairs(solveOrder) do
              commit(i2, solvedSnap[i2])
            end
          else
            commit(idx, snap)
          end
          if type(b.__rebuild) == "function" then pcall(function() return b:__rebuild() end) end
          if type(rd) == "table" and type(rd.Render) == "function" then
            pcall(function() return rd:Render() end)
          end
          if type(rd) == "table" and type(rd.Pulse) == "function" and type(snap) == "table" and snap[#snap] then
            pcall(function() rd:Pulse(snap[#snap]) end)
          end
        end
        if not inp.Ended and mod.flow.on and type(b.IsSolved) == "function" and b:IsSolved() then
          task.wait(0.08)
          if not inp.Ended and mod.flow.on and __PLUS_GEN_ALIVE and not _G.__CS_KILLED then
            if type(inp.__finish) == "function" then pcall(function() inp:__finish() end) end
            local cb = inp.Callbacks
            if type(cb) == "table" and type(cb.OnSolved) == "function" then
              pcall(cb.OnSolved)
            end
          end
        end
      end) end
    end
    do -- LOCK: bam som mep dau Target theo LockBoard:AngleAt(ServerTimeNow)
      local cls = classValues(moduleOf("LockClientMinigame"))
      if cls then hookStart(cls, function(ses)
        if not mod.lock.on then return end
        local inp, rd
        for _ = 1, 40 do
          inp = ses.__input
          rd = ses.__renderer
          if inp and rd and not inp.Ended then break end
          task.wait(0.05)
        end
        if not (inp and rd and not inp.Ended) then return end
        local b = rd.Board
        local circle = rd.Circle
        if type(b) ~= "table" or typeof(circle) ~= "Instance" then return end
        local line = circle:FindFirstChild("Line")
        if not line then return end
        local cb = inp.Callbacks
        if type(cb) ~= "table" or type(cb.OnPress) ~= "function" then return end
        local startTime = tonumber(b.Config and b.Config.StartTime) or 0
        local waitT0 = os.clock()
        while mod.lock.on and not inp.Ended and __PLUS_GEN_ALIVE and not _G.__CS_KILLED and (os.clock() - waitT0) < 3.0 do
          if workspace:GetServerTimeNow() >= startTime + 0.02 then break end
          RunA.Heartbeat:Wait()
        end
        if inp.Ended or not mod.lock.on or not __PLUS_GEN_ALIVE or _G.__CS_KILLED then return end
        local hasAngleAt = (type(b.AngleAt) == "function")
        local hasIsOnTarget = (type(b.IsOnTarget) == "function")
        local guard = 0
        while mod.lock.on and not inp.Ended and __PLUS_GEN_ALIVE and not _G.__CS_KILLED and guard < 30 do
          guard += 1
          local st = b.State
          local remaining = tonumber(st and st.Remaining) or 0
          if remaining <= 0 or rd.__broken then break end
          local target = tonumber(st.Target)
          if not target then
            RunA.Heartbeat:Wait()
            continue
          end
          local cfg = b.Config
          local half = (tonumber(cfg and cfg.TargetSize) or 45) * 0.5
          local hitThreshold = math.max(4, half * 0.88)
          local t0 = os.clock()
          local prevOff, prevRot = nil, nil
          local fired, offAtFire = false, nil
          while os.clock() - t0 < 12 and mod.lock.on and not inp.Ended and __PLUS_GEN_ALIVE and not _G.__CS_KILLED do
            if tonumber(st.Target) ~= target or (tonumber(st.Remaining) or 0) <= 0 or rd.__broken then
              fired = true
              break
            end
            local nowSrv = workspace:GetServerTimeNow()
            local okAng, srvAng = false, nil
            if hasAngleAt then
              okAng, srvAng = pcall(b.AngleAt, b, nowSrv)
            end
            local rot = (okAng and type(srvAng) == "number") and srvAng or line.Rotation
            local off = (rot - target + 180) % 360 - 180
            local dist = math.abs(off)
            local crossed = false
            if prevOff and prevRot then
              local dd = (rot - prevRot + 180) % 360 - 180
              if dd > 0 then
                crossed = (prevOff < 0 and off >= 0)
              elseif dd < 0 then
                crossed = (prevOff > 0 and off <= 0)
              end
            end
            if dist <= hitThreshold or crossed then
              local onTgt = true
              if hasIsOnTarget then
                local okT, resT = pcall(b.IsOnTarget, b, rot)
                if okT then onTgt = (resT == true) end
              end
              if onTgt then
                offAtFire = off
                pcall(function() return cb.OnPress() end)
                fired = true
                break
              end
            end
            prevOff, prevRot = off, rot
            RunA.Heartbeat:Wait()
          end
          if not fired then
            break
          end
          if offAtFire ~= nil then
            logL[#logL + 1] = { sp = tonumber(cfg and cfg.Speed), sz = tonumber(cfg and cfg.TargetSize), off = offAtFire }
            if #logL > 200 then table.remove(logL, 1) end
          end
          local postT0 = os.clock()
          repeat
            RunA.Heartbeat:Wait()
          until inp.Ended or not mod.lock.on or (tonumber(st.Remaining) or 0) < remaining or tonumber(st.Target) ~= target or (os.clock() - postT0) >= 0.05
        end
      end) end
    end
    do -- CONNECT: noi dung Mates qua __begin/__release (input that) - nhip paced()
      local cls = classValues(moduleOf("ConnectClientMinigame"))
      if cls then hookStart(cls, function(ses)
        if not mod.conn.on then return end
        local inp, rd
        for _ = 1, 16 do
          inp = ses.__input
          rd = ses.__renderer
          if inp and rd and not inp.Ended and type(inp.Board) == "table"
            and type(inp.Board.Mates) == "table" and next(inp.Board.Mates) ~= nil
            and type(rd.Blobs) == "table" then
            break
          end
          task.wait(0.5)
        end
        if not (inp and rd and not inp.Ended) then return end
        task.wait(0.5)
        if inp.Ended or not mod.conn.on then return end
        local board = inp.Board
        local function ctr(i)
          local f = rd.Blobs[i]
          if typeof(f) ~= "Instance" then return nil end
          local go = f :: any
          return Vector2.new(go.AbsolutePosition.X + go.AbsoluteSize.X / 2, go.AbsolutePosition.Y + go.AbsoluteSize.Y / 2)
        end
        local guard = 0
        while mod.conn.on and not inp.Ended and guard < 12 do
          guard += 1
          local links = board.Links
          local pending = nil
          for i, mate in pairs(board.Mates) do
            i = tonumber(i)
            mate = tonumber(mate)
            if i and mate and links[tonumber(i)] == nil then
              pending = { i, mate }
              break
            end
          end
          if not pending then break end
          local c1, c2 = ctr(pending[1]), ctr(pending[2])
          if c1 and c2 then
            inp:__begin(pending[1], c1)
            inp:__release(c2)
            hlogC[#hlogC + 1] = { a = pending[1], b = pending[2] }
            if #hlogC > 60 then table.remove(hlogC, 1) end
          end
          task.wait(paced())
        end
        task.wait(0.4)
      end) end
    end
    do -- GEAR solver + tracker: danh dau activeSessions (ESP ha 3s) & tu dong xoay banh rang khi bat Gear Solver
      local cls = classValues(moduleOf("GearClientMinigame"))
      if cls then hookStart(cls, function(ses)
        local inp, rd = ses.__input, ses.__renderer
        local t0 = os.clock()
        while (inp == nil or rd == nil) and os.clock() - t0 < 8 and __PLUS_GEN_ALIVE and not _G.__CS_KILLED do
          task.wait(0.2)
          inp = ses.__input
          rd = ses.__renderer
        end
        while inp and inp.Ended == false and __PLUS_GEN_ALIVE and not _G.__CS_KILLED do
          if mod.gearSolve.on and rd and rd.__flying ~= nil and rd.__flight == nil and not rd.__isSpinning then
            task.wait(0.05)
            local cb = inp.Callbacks
            local onTurn = type(cb) == "table" and cb.OnTurn
            while mod.gearSolve.on and not inp.Ended and rd.__flying ~= nil and rd.__flight == nil and not rd.__isSpinning and __PLUS_GEN_ALIVE and not _G.__CS_KILLED do
              local dt = RunA.Heartbeat:Wait()
              if not (mod.gearSolve.on and not inp.Ended and not rd.__isSpinning) then break end
              local stepDeg = math.clamp((dt or 0.016) * 1080, 18, 65)
              if type(onTurn) == "function" then
                pcall(onTurn, stepDeg)
              end
            end
          else
            task.wait(0.15)
          end
        end
      end) end
    end
    local espFolder, espConn, hlPool, bbPool, boxPool, slotUsed, tracked = nil, nil, {}, {}, {}, {}, {}
    local gearPool, gearIng, gearAddConn, gearRemConn = {}, nil, nil, nil
    local MAXD, CAP = 200, 8
    local accA743 = 0
    local idleG = 0
    local function espClean()
      for _, e in pairs(tracked) do
        if e.hl then e.hl.Enabled = false e.hl.Adornee = nil end
        if e.bb then e.bb.Enabled = false e.bb.Adornee = nil end
        if e.box then e.box.Visible = false e.box.Adornee = nil end
        if e.slot then slotUsed[e.slot] = nil end
        if e.ghl and e.ghl.Parent then pcall(function() e.ghl.Enabled = true end) end
        e.hl, e.bb, e.box, e.slot, e.ghl = nil, nil, nil, nil, nil
      end
      table.clear(tracked)
      table.clear(slotUsed)
    end
    local function allocSlot()
      for s = 1, CAP do
        if not slotUsed[s] then
          slotUsed[s] = true
          return s
        end
      end
      return nil
    end
    local function espBuild()
      if espFolder and espFolder.Parent then return end
      espFolder = Instance.new("Folder")
      espFolder.Name = "CSPlus_A743_GearESP"
      espFolder.Parent = workspace
      for i = 1, CAP do
        local box = Instance.new("BoxHandleAdornment")
        box.Name = "CSPlus_A743_GearBox"
        box.Color3 = Color3.fromRGB(255, 205, 0)
        box.Transparency = 0.35
        box.AlwaysOnTop = true
        box.ZIndex = 8
        box.Size = Vector3.new(2.2, 2.2, 2.2)
        box.Visible = false
        box.Parent = espFolder
        boxPool[i] = box
        local bb = Instance.new("BillboardGui")
        bb.Name = "CSPlus_A743_GearTag"
        bb.Size = UDim2.fromOffset(140, 22)
        bb.StudsOffsetWorldSpace = Vector3.new(0, 3, 0)
        bb.AlwaysOnTop = true
        bb.Enabled = false
        local tl = Instance.new("TextLabel")
        tl.Name = "TextLabel"
        tl.Size = UDim2.fromScale(1, 1)
        tl.BackgroundTransparency = 1
        tl.Font = Enum.Font.GothamBold
        tl.TextScaled = true
        tl.TextColor3 = Color3.fromRGB(255, 220, 80)
        tl.TextStrokeTransparency = 0.2
        tl.Text = "Gear"
        tl.Parent = bb
        bb.Parent = espFolder
        bbPool[i] = bb
      end
    end
    local gearTick = LPH_NO_VIRTUALIZE(function(dt)
      for ses in pairs(active) do
        local i2 = ses.__input
        if not i2 or i2.Ended ~= false then active[ses] = nil end
      end
      local interval = (mod.gear.on and next(active) ~= nil) and 3 or 1
      accA743 = accA743 + dt
      if accA743 < interval then return end
      accA743 = 0
      if not mod.gear.on then
        if mod.gearStop then pcall(mod.gearStop) end
        return
      end
      idleG = 0
      espBuild()
      local chr = LPA.Character
      local hrp = chr and chr:FindFirstChild("HumanoidRootPart")
      if not hrp then
        espClean()
        return
      end
      local seen = {}
      local mapInst = workspace:FindFirstChild("Map")
      local ing = mapInst and mapInst:FindFirstChild("Ingame")
      if not ing then
        if gearIng then
          gearIng = nil
          table.clear(gearPool)
          if gearAddConn then pcall(function() gearAddConn:Disconnect() end) gearAddConn = nil end
          if gearRemConn then pcall(function() gearRemConn:Disconnect() end) gearRemConn = nil end
        end
        espClean()
        return
      end
      if ing ~= gearIng then
        gearIng = ing
        table.clear(gearPool)
        espClean()
        if gearAddConn then pcall(function() gearAddConn:Disconnect() end) gearAddConn = nil end
        if gearRemConn then pcall(function() gearRemConn:Disconnect() end) gearRemConn = nil end
        for _, d0 in ipairs(ing:GetDescendants()) do
          if d0:IsA("Model") and d0.Name == "Gear" then gearPool[d0] = true end
        end
        gearAddConn = ing.DescendantAdded:Connect(function(d0)
          if d0:IsA("Model") and d0.Name == "Gear" then gearPool[d0] = true end
        end)
        gearRemConn = ing.DescendantRemoving:Connect(function(d0)
          gearPool[d0] = nil
        end)
      end
      for d, isCand in pairs(gearPool) do
        if not (d.Parent and d:IsDescendantOf(ing)) then
          gearPool[d] = nil
        elseif isCand == true and d:IsA("Model") and d.Name == "Gear" then
          local realG = (d:GetAttribute("__NP_REAL_GEAR") == true)
          local ghl = d:FindFirstChild("GearHighlight")
          if ghl then
            realG = true
          elseif not realG then
            local prompt = d:FindFirstChildWhichIsA("ProximityPrompt", true)
            if prompt then
              local act = tostring(prompt.ActionText):lower()
              local obj = tostring(prompt.ObjectText):lower()
              if act:find("pick") or act:find("take") or act:find("grab") or act:find("collect")
                 or act:find("gear") or obj:find("gear") then
                realG = true
              end
            end
          end
          if realG then
            if d:GetAttribute("__NP_REAL_GEAR") ~= true then
              pcall(function() d:SetAttribute("__NP_REAL_GEAR", true) end)
            end
            local bp = (ghl and ghl.Parent and ghl.Parent:IsA("BasePart") and ghl.Parent)
              or d.PrimaryPart
              or d:FindFirstChildWhichIsA("BasePart", true)
            if bp and bp.Size.Magnitude <= 25 then
              local ok, pv = pcall(function() return bp.Position end)
              if ok and pv then
                local kc = (hrp.Position - pv).Magnitude
                if kc <= (tracked[d] and MAXD or 185) then
                  local entry = tracked[d]
                  if not entry then
                    local s = allocSlot()
                    if s then
                      entry = { slot = s, hl = hlPool[s], bb = bbPool[s], box = boxPool[s], dist = kc, ghl = ghl }
                      tracked[d] = entry
                    end
                  else
                    entry.dist = kc
                    entry.ghl = ghl or entry.ghl
                  end
                  if entry then
                    seen[d] = true
                    if entry.hl then
                      entry.hl.Enabled = false
                      entry.hl.Adornee = nil
                    end
                    entry.box.Adornee = bp
                    entry.box.Size = bp.Size + Vector3.new(0.3, 0.3, 0.3)
                    entry.box.Visible = true
                    entry.bb.Adornee = bp
                    entry.bb.Enabled = true
                    entry.bb.TextLabel.Text = string.format("Gear [%dm]", math.floor(kc + 0.5))
                  end
                end
              end
            end
          else
            gearPool[d] = false
          end
        end
      end
      for d, entry in pairs(tracked) do
        if seen[d] and d.Parent and d:IsDescendantOf(ing) then
          entry.miss = 0
        else
          entry.miss = (entry.miss or 0) + 1
          if not (d.Parent and d:IsDescendantOf(workspace)) or entry.miss >= 2 then
            if entry.hl then entry.hl.Enabled = false entry.hl.Adornee = nil end
            if entry.bb then entry.bb.Enabled = false entry.bb.Adornee = nil end
            if entry.box then entry.box.Visible = false entry.box.Adornee = nil end
            if entry.slot then slotUsed[entry.slot] = nil end
            tracked[d] = nil
          end
        end
      end
    end)
    function mod.gearStart()
      if mod.gear.on then return end
      mod.gear.on = true
      espBuild()
      if not espConn then
        espConn = RunA.Heartbeat:Connect(gearTick)
      end
    end
    function mod.gearStop()
      mod.gear.on = false
      if espConn then pcall(function() espConn:Disconnect() end) espConn = nil end
      if gearAddConn then pcall(function() gearAddConn:Disconnect() end) gearAddConn = nil end
      if gearRemConn then pcall(function() gearRemConn:Disconnect() end) gearRemConn = nil end
      gearIng = nil
      table.clear(gearPool)
      espClean()
      if espFolder then pcall(function() espFolder:Destroy() end) espFolder = nil table.clear(hlPool) table.clear(bbPool) table.clear(boxPool) end
    end
    return mod
  end)
  if okA743 and type(modA743) == "table" then genA743 = modA743 end
end
-- [r39] Auto Generator & Close UI sections retired; Minigame Helpers preserved



pcall(function()
  local mgTabbox = staminaTab:AddRightTabbox("Minigame Helpers")
  local mSec = mgTabbox:AddTab("Solvers")
  local mPaceSec = mgTabbox:AddTab("Pacing")
  CFG_UI["GenFlow"] = mSec:AddToggle("GenFlow", {
    Text = "Flow Solver",
    Default = false,
    Callback = function(v)
      if uiBoot then return end
      if genA743 then genA743.flow.on = v and true or false end
    end,
  })
  CFG_UI["GenLock"] = mSec:AddToggle("GenLock", {
    Text = "Lock Solver",
    Default = false,
    Callback = function(v)
      if uiBoot then return end
      if genA743 then genA743.lock.on = v and true or false end
    end,
  })
  CFG_UI["GenConnect"] = mSec:AddToggle("GenConnect", {
    Text = "Connect Solver",
    Default = false,
    Callback = function(v)
      if uiBoot then return end
      if genA743 then genA743.conn.on = v and true or false end
    end,
  })
  CFG_UI["GenGearSolve"] = mSec:AddToggle("GenGearSolve", {
    Text = "Gear Solver",
    Default = genA743 and genA743.gearSolve.on or false,
    Callback = function(v)
      if uiBoot then return end
      local on = v and true or false
      if genA743 and genA743.gearSolve then genA743.gearSolve.on = on end
      v2.set("a743mGearSolve", on)
    end,
  })
  Host.setGearEsp = function(v)
    if genA743 then
      if v then genA743.gearStart() else genA743.gearStop() end
    end
  end
  CFG_UI["GenGear"] = mSec:AddToggle("GenGear", {
    Text = "Gear ESP",
    Default = false,
    Callback = function(v)
      if uiBoot then return end
      if genA743 then
        if v then genA743.gearStart() else genA743.gearStop() end
      end
    end,
  })
  CFG_UI["GenFlowMin"] = mPaceSec:AddSlider("GenFlowMin", {
    Text = "Flow Min Solve (s)",
    Min = 1.0,
    Max = 10.0,
    Default = genA743 and genA743.flowMin or 2.0,
    Rounding = 1,
    Callback = function(v)
      if uiBoot then return end
      local n = math.clamp(tonumber(v) or 2.0, 1.0, 10.0)
      if genA743 then genA743.flowMin = n end
      v2.set("a743mFlowMin", n)
    end,
  })
  CFG_UI["GenFlowMax"] = mPaceSec:AddSlider("GenFlowMax", {
    Text = "Flow Max Solve (s)",
    Min = 1.0,
    Max = 10.0,
    Default = genA743 and genA743.flowMax or 5.0,
    Rounding = 1,
    Callback = function(v)
      if uiBoot then return end
      local n = math.clamp(tonumber(v) or 5.0, 1.0, 10.0)
      if genA743 then genA743.flowMax = n end
      v2.set("a743mFlowMax", n)
    end,
  })
  CFG_UI["GenPace"] = mPaceSec:AddSlider("GenPace", {
    Text = "Solver Pace (s)",
    Min = 0.05,
    Max = 0.6,
    Default = 0.15,
    Rounding = 2,
    Callback = function(v)
      if uiBoot then return end
      if genA743 then genA743.pace = tonumber(v) or 0.15 end
    end,
  })
  CFG_UI["GenJit"] = mPaceSec:AddSlider("GenJit", {
    Text = "Pace jitter",
    Min = 0,
    Max = 0.5,
    Default = 0.2,
    Rounding = 2,
    Callback = function(v)
      if uiBoot then return end
      if genA743 then genA743.jit = tonumber(v) or 0.2 end
    end,
  })
end)

local abCoreTabbox = blockTab:AddLeftTabbox("Core & Timing")
local coreBlockSection = abCoreTabbox:AddTab("Main")
local timingBlockSection = abCoreTabbox:AddTab("Timing")

CFG_UI["AutoBlock"] = coreBlockSection:AddToggle("AutoBlock", {
  Text = "Auto Block",
  Default = autoBlock,
  Callback = function(value20)
    if uiBoot then return end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.toggleAB then
      _G.__CS_BLK_LOG.toggleAB(value20, false)
    end
  end,
})

local abKeybind = tostring(v2.get("guestAutoBlockKeybind", "None") or "None")
local function readAbKeybindStr()
  local kb = CFG_UI["ABKey"]
  local kv = kb and rawget(kb, "Value")
  if typeof(kv) == "EnumItem" then
    return kv.Name
  elseif type(kv) == "string" and kv ~= "" then
    return kv
  end
  return abKeybind
end
local function applyAbKeybindStr(v)
  local ks = (typeof(v) == "EnumItem" and v.Name) or (type(v) == "table" and tostring(v[1] or "None")) or tostring(v or "None")
  if ks == "" or ks == "Unknown" then ks = "None" end
  abKeybind = ks
  v2.set("guestAutoBlockKeybind", ks)
  local kb = CFG_UI["ABKey"]
  if kb and kb.SetValue then
    pcall(function() kb:SetValue({ ks, "Toggle" }) end)
  end
end

CFG_UI["ABKey"] = CFG_UI["AutoBlock"]:AddKeyPicker("ABKey", {
  Text = "Toggle Auto Block Keybind",
  Default = (abKeybind ~= "None" and abKeybind ~= "") and abKeybind or "None",
  Mode = "Toggle",
  SyncToggleState = true,
  ChangedCallback = function(newKey)
    local ks = (typeof(newKey) == "EnumItem" and newKey.Name) or tostring(newKey or "None")
    if ks == "" or ks == "Unknown" then ks = "None" end
    abKeybind = ks
    v2.set("guestAutoBlockKeybind", ks)
  end,
})

CFG_UI["ABM1Detect"] = coreBlockSection:AddDropdown("ABM1Detect", {
  Text = "M1 Detection",
  Values = { "Sound", "Animation" },
  Default = a742oAnimM1 and "Animation" or "Sound",
  Multi = false,
  Callback = function(v)
    if uiBoot then return end
    local isAnim = (v == "Animation")
    a742oAnimM1 = isAnim
    v2.set("a742oAnimM1", isAnim)
    v2.set("blockM1Detect", isAnim and "Animation" or "Sound")
  end,
})

CFG_UI["ABBlockMode"] = coreBlockSection:AddDropdown("ABBlockMode", {
  Text = "Block Detection",
  Values = { "Cone", "Hitbox" },
  Default = a742pHitboxMode and "Hitbox" or "Cone",
  Multi = false,
  Callback = function(v)
    if uiBoot then return end
    local isHitbox = (v == "Hitbox")
    a742pHitboxMode = isHitbox
    v2.set("a742pHitboxMode", isHitbox)
    v2.set("blockDetectMode", isHitbox and "Hitbox" or "Cone")
    if isHitbox and _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.clearConeWatchers then pcall(_G.__CS_BLK_LOG.clearConeWatchers) end
    if not isHitbox and a742pClearBoxes then pcall(a742pClearBoxes) end
    if a742pSyncLoop then pcall(a742pSyncLoop) end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.syncVis then _G.__CS_BLK_LOG.syncVis() end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["BlockDelay"] = timingBlockSection:AddSlider("BlockDelay", {
  Text = "Block Delay (s)",
  Min = 0,
  Max = 2,
  Default = blockDelay,
  Rounding = 2,
  Callback = function(value21)
    if uiBoot then return end
    blockDelay = value21
    v2.set("guestBlockDelay", value21)
  end,
})

do
  local windupBox = blockTab:AddRightGroupbox("Windup Delay", "timer")
  for _, info in ipairs(KILLER_WINDUPS) do
    windupBox:AddSlider("Windup_" .. info.key, {
      Text = info.label,
      Min = 0,
      Max = info.ms,
      Default = killerDelayMs[info.key],
      Rounding = 0,
      Suffix = " ms",
      Callback = function(value)
        killerDelayMs[info.key] = value
        v2.set("abWindup_" .. info.key, value)
      end,
    })
  end
end

CFG_UI["BlockCD"] = timingBlockSection:AddSlider("BlockCD", {
  Text = "Block Cooldown (s)",
  Min = 0.05,
  Max = 2,
  Default = v11,
  Rounding = 2,
  Callback = function(value29)
    if uiBoot then return end
    v11 = value29
    v2.set("guestBlockCooldown", value29)
  end,
})

CFG_UI["Telemetry"] = timingBlockSection:AddToggle("Telemetry", {
  Text = "Telemetry",
  Default = v2.get("a720Telemetry", false),
  Callback = function(valueTE)
    if uiBoot then return end
    v2.set("a720Telemetry", valueTE)
  end,
})

local abTuneTabbox = blockTab:AddLeftGroupbox("Detection Tuning", "sliders")
local hbBlockSection = abTuneTabbox:AddDependencyBox()
hbBlockSection:SetupDependencies({ { CFG_UI["ABBlockMode"], "Hitbox" } })
local coneBlockSection = abTuneTabbox:AddDependencyBox()
coneBlockSection:SetupDependencies({ { CFG_UI["ABBlockMode"], "Cone" } })

CFG_UI["ABHbWire"] = hbBlockSection:AddToggle("ABHbWire", {
  Text = "Show Hitbox Wireframe",
  Default = a742pShowWire,
  Callback = function(v)
    if uiBoot then return end
    a742pShowWire = v and true or false
    v2.set("a742pShowWire", a742pShowWire)
    if a742pSyncLoop then pcall(a742pSyncLoop) end
  end,
})
if a742pHitboxMode and a742pSyncLoop then
  task.defer(a742pSyncLoop)
end

CFG_UI["ABHbLen"] = hbBlockSection:AddSlider("ABHbLen", {
  Text = "Hitbox Length Scale",
  Min = 0.5,
  Max = 3,
  Default = a742pLenScale,
  Rounding = 2,
  Callback = function(value21l)
    if uiBoot then return end
    a742pLenScale = value21l
    v2.set("a742pLenScale", value21l)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["ABHbWid"] = hbBlockSection:AddSlider("ABHbWid", {
  Text = "Hitbox Width Scale",
  Min = 0.5,
  Max = 3,
  Default = a742pWidScale,
  Rounding = 2,
  Callback = function(value21w)
    if uiBoot then return end
    a742pWidScale = value21w
    v2.set("a742pWidScale", value21w)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["ABZExpOn"] = hbBlockSection:AddToggle("ABZExpOn", {
  Text = "Z Expander (Speed Predict)",
  Default = a742pZExpOn,
  Callback = function(v)
    if uiBoot then return end
    a742pZExpOn = v
    v2.set("a742pZExpOn", v)
    if a742pSyncLoop then pcall(a742pSyncLoop) end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["ABZExpSens"] = hbBlockSection:AddSlider("ABZExpSens", {
  Text = "Z Predict Sensitivity",
  Min = 0.2,
  Max = 2.5,
  Default = a742pZExpSens,
  Rounding = 2,
  Callback = function(v)
    if uiBoot then return end
    a742pZExpSens = v
    v2.set("a742pZExpSens", v)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["ABAntiSpinOn"] = hbBlockSection:AddToggle("ABAntiSpinOn", {
  Text = "Anti-Spin X (Flick Catch)",
  Default = a742pAntiSpinOn,
  Callback = function(v)
    if uiBoot then return end
    a742pAntiSpinOn = v
    v2.set("a742pAntiSpinOn", v)
    if a742pSyncLoop then pcall(a742pSyncLoop) end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["ABAntiSpinSens"] = hbBlockSection:AddSlider("ABAntiSpinSens", {
  Text = "Anti-Spin X Sensitivity",
  Min = 0.2,
  Max = 2.5,
  Default = a742pAntiSpinSens,
  Rounding = 2,
  Callback = function(v)
    if uiBoot then return end
    a742pAntiSpinSens = v
    v2.set("a742pAntiSpinSens", v)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["ShowVisCone"] = coneBlockSection:AddToggle("ShowVisCone", {
  Text = "Show Vision Cone",
  Default = default,
  Callback = function(v)
    if uiBoot then return end
    default = v and true or false
    v2.set("guestShowVisionRange", default)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.syncVis then _G.__CS_BLK_LOG.syncVis() end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["Facing"] = coneBlockSection:AddToggle("Facing", {
  Text = "Show Outer Circle",
  Default = v8,
  Callback = function(value23)
    if uiBoot then return end
    v8 = value23 and true or false
    v2.set("guestVerifyFacingCheckOn", v8)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.syncVis then _G.__CS_BLK_LOG.syncVis() end
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["CircleRange"] = coneBlockSection:AddSlider("CircleRange", {
  Text = "Circle Range",
  Min = 5,
  Max = 35,
  Default = circleRange,
  Rounding = 1,
  Callback = function(val)
    if uiBoot then return end
    circleRange = val
    v2.set("guestCircleRange", val)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["VisRange"] = coneBlockSection:AddSlider("VisRange", {
  Text = "Cone Length",
  Min = 2,
  Max = 25,
  Default = visionRange,
  Rounding = 1,
  Callback = function(value24)
    if uiBoot then return end
    visionRange = value24
    v2.set("guestVisionRange", value24)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

CFG_UI["VisAngle"] = coneBlockSection:AddSlider("VisAngle", {
  Text = "Cone Angle",
  Min = 15,
  Max = 200,
  Default = visionAngle,
  Rounding = 0,
  Callback = function(value25)
    if uiBoot then return end
    visionAngle = value25
    v2.set("guestVisionAngle", value25)
    if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.refreshPose then pcall(_G.__CS_BLK_LOG.refreshPose) end
  end,
})

do
  local hbPrevSection = blockTab:AddRightGroupbox("3D Hitbox & Cone Preview", "box")
  local modeLabel = hbPrevSection:AddLabel("", true)
  local function syncModeLabel()
    modeLabel:SetText("Preview: " .. tostring(CFG_UI["ABBlockMode"].Value) .. " | Visual guide only")
  end
  CFG_UI["ABBlockMode"]:OnChanged(syncModeLabel)
  syncModeLabel()
  CFG_UI["ABHbPreview"] = hbPrevSection:AddToggle("ABHbPreview", {
    Text = "3D Hitbox Preview",
    Default = a742pPreviewOn,
    Callback = function(v)
      if uiBoot then return end
      a742pPreviewOn = v
      v2.set("a742pPreviewOn", v)
      if a742pSetPreview then pcall(a742pSetPreview, v) end
    end,
  })
  if a742pPreviewGui then
    local okPass = pcall(function()
      if type(hbPrevSection.AddUIPassthrough) == "function" then
        hbPrevSection:AddUIPassthrough("ABEmbeddedPreview", {
          Instance = a742pPreviewGui,
          Height = 236,
          Visible = true,
        })
      else
        error("fallback")
      end
    end)
    if not okPass then
      pcall(function()
        a742pPreviewGui.Parent = hbPrevSection.Container or hbPrevSection
        if hbPrevSection.Resize then hbPrevSection:Resize() end
      end)
    end
  end
  if a742pPreviewGui then
    oceanUI.watch(a742pPreviewGui, function(active)
      if a742pSetPreview then a742pSetPreview(a742pPreviewOn and active) end
    end)
  end
  if a742pPreviewOn and a742pSetPreview then
    task.defer(a742pSetPreview, true)
  end
end

do
  local gTabs = _G.CS_COMBAT_EXT and _G.CS_COMBAT_EXT._guestTabs
  local guestTabbox = (gTabs and gTabs.tb) or combatTab:AddLeftTabbox("Guest 1337")
  local aimSec = (gTabs and gTabs.punch) or guestTabbox:AddTab("Punch")
  local chargeSec = (gTabs and gTabs.charge) or guestTabbox:AddTab("Charge")
  local hdtKeoSection = (gTabs and gTabs.hdt) or guestTabbox:AddTab("HDT")

  CFG_UI["AutoPunch"] = aimSec:AddToggle("AutoPunch", {
    Text = "Auto Punch",
    Default = autoPunch,
    Callback = function(v)
      if uiBoot then return end
      autoPunch = v
      v2.set("guestAutoPunchOn", v)
      syncSurvivorCombatHooks()
    end,
  })
  CFG_UI["AutoDelay"] = aimSec:AddSlider("AutoDelay", {
    Text = "Delay (s)",
    Min = 0,
    Max = 2,
    Default = v12,
    Rounding = 2,
    Callback = function(v)
      if uiBoot then return end
      v12 = v
      v2.set("guestAutoPunchDelay", v)
    end,
  })
  CFG_UI["AimPunch"] = aimSec:AddToggle("AimPunch", {
    Text = "Aimbot Punch",
    Default = aimPunch,
    Callback = function(v)
      if uiBoot then return end
      aimPunch = v
      v2.set("guestAimPunchActive", v)
      syncSurvivorCombatHooks()
    end,
  })
  CFG_UI["PunchPred"] = aimSec:AddSlider("PunchPred", {
    Text = "Prediction (frame)",
    Min = 0,
    Max = 6,
    Default = punchPrediction,
    Rounding = 1,
    Callback = function(v)
      if uiBoot then return end
      punchPrediction = v
      v2.set("guestPunchPrediction", v)
    end,
  })
  CFG_UI["AimDur"] = aimSec:AddSlider("AimDur", {
    Text = "Steer duration (s)",
    Min = 0.1,
    Max = 1.5,
    Default = v10,
    Rounding = 2,
    Callback = function(v)
      if uiBoot then return end
      v10 = v
      v2.set("guestAimPunchDuration", v)
    end,
  })

  CFG_UI["AutoCharge"] = chargeSec:AddToggle("AutoCharge", {
    Text = "Auto Charge",
    Default = autoCharge,
    Callback = function(v)
      if uiBoot then return end
      autoCharge = v and true or false
      v2.set("guestAutoChargeOn", autoCharge)
      syncSurvivorCombatHooks()
    end,
  })
  CFG_UI["ChargeAim"] = chargeSec:AddToggle("ChargeAim", {
    Text = "Charge Aim",
    Default = chargeAim,
    Callback = function(v)
      if uiBoot then return end
      chargeAim = v and true or false
      v2.set("chargeAimOn", chargeAim)
      v2.set("guestChargeAimOn", chargeAim)
      syncSurvivorCombatHooks()
    end,
  })
  CFG_UI["ChargeMaxRange"] = chargeSec:AddSlider("ChargeMaxRange", {
    Text = "Charge Max Range",
    Min = 10,
    Max = 35,
    Default = chargeMaxRange,
    Rounding = 0,
    Callback = function(v)
      if uiBoot then return end
      chargeMaxRange = v
      v2.set("chargeMaxRangeVal", v)
    end,
  })

  pcall(function() CFG_UI["HDTKeo"] = hdtKeoSection:AddToggle("HDTKeo", {
    Text = "Body Pull (HDT)",
    Default = hdtKeo,
    Callback = function(v) if uiBoot then return end hdtKeo = v v2.set("guestHDTKeoThan", v) syncSurvivorCombatHooks() end,
  }) end)
  pcall(function() CFG_UI["HDTSpd"] = hdtKeoSection:AddSlider("HDTSpd", {
    Text = "HDT Speed",
    Min = 5,
    Max = 20,
    Default = hdtSpeed,
    Rounding = 0,
    Callback = function(v) if uiBoot then return end hdtSpeed = v v2.set("guestHDTSpeed", v) end,
  }) end)
  pcall(function() CFG_UI["HDTDur"] = hdtKeoSection:AddSlider("HDTDur", {
    Text = "HDT Duration",
    Min = 0.1,
    Max = 0.6,
    Default = math.clamp(tonumber(v2.get("guestHDTDuration", 0.6)) or 0.6, 0.1, 0.6),
    Rounding = 2,
    Suffix = "s",
    Callback = function(v) if uiBoot then return end v2.set("guestHDTDuration", v) end,
  }) end)
  CFG_UI["NoHDTCD"] = hdtKeoSection:AddToggle("NoHDTCD", {
    Text = "No HDT Cooldown",
    Default = v17,
    Callback = function(value27)
      if uiBoot then return end
      v17 = value27
      v2.set("noHDTCooldown", value27)
    end,
  })
end

do
  local pingBox = blockTab:AddRightGroupbox("Ping Compensation", "wifi")
  local pingLabel = pingBox:AddLabel("Ping: measuring...", true)

  pingBox:AddToggle("ABPingOn", {
    Text = "Ping Compensation",
    Tooltip = "Blocks earlier and widens range, cone and hitbox when your ping is above the baseline.",
    Default = abPing.on,
    Callback = function(value)
      abPing.on = value and true or false
      v2.set("abPingOn", abPing.on)
    end,
  })
  CFG_UI["ABPingBase"] = pingBox:AddSlider("ABPingBase", {
    Text = "Baseline Ping (ms)",
    Tooltip = "Your normal ping. Windup delays are assumed to be tuned for this value.",
    Min = 5, Max = 150, Default = abPing.base, Rounding = 0, Suffix = " ms",
    Callback = function(value)
      abPing.base = value
      v2.set("abPingBase", value)
    end,
  })
  pingBox:AddSlider("ABPingGain", {
    Text = "Compensation Strength",
    Min = 25, Max = 250, Default = abPing.gain, Rounding = 0, Suffix = " %",
    Callback = function(value)
      abPing.gain = value
      v2.set("abPingGain", value)
    end,
  })
  pingBox:AddToggle("ABPingReach", {
    Text = "Extend Range With Ping",
    Tooltip = "Adds the distance the killer covers during the extra latency to the cone, circle and hitbox.",
    Default = abPing.reach,
    Callback = function(value)
      abPing.reach = value and true or false
      v2.set("abPingReach", abPing.reach)
    end,
  })
  pingBox:AddButton({
    Text = "Set Baseline To Current Ping",
    Func = function()
      local value = math.clamp(math.floor(abPing.ms() + 0.5), 5, 150)
      abPing.base = value
      v2.set("abPingBase", value)
      pcall(function()
        CFG_UI["ABPingBase"]:SetValue(value)
      end)
    end,
  })

  local lastShown = ""
  local labelClock = 0
  local labelConn = runService.Heartbeat:Connect(function()
    if not __PLUS_GEN_ALIVE or _G.__CS_KILLED then
      return
    end
    local now = os.clock()
    if now - labelClock < 0.5 then
      return
    end
    labelClock = now
    local shown = string.format("Ping: %d ms (%+d vs baseline) | window +%d ms", math.floor(abPing.ms() + 0.5),
      math.floor(abPing.ms() - abPing.base + 0.5), math.floor(abPing.extra() * 1000 + 0.5))
    if shown ~= lastShown then
      lastShown = shown
      pcall(function()
        pingLabel:SetText(shown)
      end)
    end
  end)
  table.insert(Host.cleanup, function()
    labelConn:Disconnect()
  end)
end

do
  local shakeBox = blockTab:AddRightGroupbox("Hitbox Shake", "move")
  CFG_UI["ABHbShake"] = shakeBox:AddToggle("ABHbShake", {
    Text = "Hitbox Shake",
    Tooltip = "Very blatant, use at ur own risk.",
    Default = abPing.shake.on,
    Callback = function(value)
      abPing.shake.on = value and true or false
      v2.set("abHbShake", abPing.shake.on)
      if not abPing.shake.on and abPing.shake.active and abPing.shake.finish then
        pcall(abPing.shake.finish)
      end
    end,
  })
  shakeBox:AddLabel("Very blatant, use at ur own risk. Only the server-side hitbox moves, you do not see it.", true)
  shakeBox:AddDropdown("ABHbShakeMode", {
    Text = "Shake Mode",
    Tooltip = "Blatant: jumps to the center of the M1 hitbox and sways. Legit: eases to the nearest edge, short and small.",
    Values = { "Blatant", "Legit" },
    Default = abPing.shake.mode == "Legit" and 2 or 1,
    Callback = function(value)
      abPing.shake.mode = value
      v2.set("abHbShakeMode", value)
    end,
  })
  shakeBox:AddSlider("ABHbShakeDur", {
    Text = "Drag Duration",
    Tooltip = "How long the hitbox drag lasts after each block. Lower is less obvious.",
    Min = 0.03, Max = 0.6, Default = abPing.shake.duration, Rounding = 2, Suffix = " s",
    Callback = function(value)
      abPing.shake.duration = value
      v2.set("abHbShakeDur", value)
    end,
  })
  shakeBox:AddSlider("ABHbShakeMove", {
    Text = "Max Move Distance",
    Tooltip = "Skips the drag when the killer hitbox is farther than this (Legit caps it at 6).",
    Min = 3, Max = 25, Default = abPing.shake.maxMove, Rounding = 0, Suffix = " studs",
    Callback = function(value)
      abPing.shake.maxMove = value
      v2.set("abHbShakeMove", value)
    end,
  })
  shakeBox:AddSlider("ABHbShakeWidth", {
    Text = "Sway Width (Blatant)",
    Min = 0, Max = 100, Default = abPing.shake.width, Rounding = 0, Suffix = " %",
    Callback = function(value)
      abPing.shake.width = value
      v2.set("abHbShakeWidth", value)
    end,
  })
end

do
  local baitBox = blockTab:AddRightGroupbox("Anti Bait", "shield")

  baitBox:AddToggle("BaitFacing", {
    Text = "Facing Check",
    Tooltip = "Skips the block when the killer is not looking at you.",
    Default = antiBait.facing,
    Callback = function(value)
      antiBait.facing = value and true or false
      v2.set("abBaitFacing", antiBait.facing)
    end,
  })
  baitBox:AddSlider("BaitFacingAngle", {
    Text = "Facing Angle",
    Min = 20, Max = 180, Default = antiBait.facingAngle, Rounding = 0, Suffix = " deg",
    Callback = function(value)
      antiBait.facingAngle = value
      v2.set("abBaitFacingAngle", value)
    end,
  })
  baitBox:AddToggle("BaitSpin", {
    Text = "Anti Spin",
    Tooltip = "Skips the block when the killer is spinning around.",
    Default = antiBait.spin,
    Callback = function(value)
      antiBait.spin = value and true or false
      v2.set("abBaitSpin", antiBait.spin)
    end,
  })
  baitBox:AddSlider("BaitSpinLimit", {
    Text = "Spin Limit (0.5 s)",
    Min = 90, Max = 720, Default = antiBait.spinLimit, Rounding = 0, Suffix = " deg",
    Callback = function(value)
      antiBait.spinLimit = value
      v2.set("abBaitSpinLimit", value)
    end,
  })
  baitBox:AddToggle("BaitZ", {
    Text = "Z Expansion",
    Tooltip = "Only blocks inside a forward box in front of the killer.",
    Default = antiBait.zExpand,
    Callback = function(value)
      antiBait.zExpand = value and true or false
      v2.set("abBaitZ", antiBait.zExpand)
    end,
  })
  baitBox:AddSlider("BaitZExtra", {
    Text = "Z Extra Reach",
    Min = 0, Max = 20, Default = antiBait.zExtra, Rounding = 1, Suffix = " st",
    Callback = function(value)
      antiBait.zExtra = value
      v2.set("abBaitZExtra", value)
    end,
  })
  baitBox:AddSlider("BaitZWidth", {
    Text = "Box Width",
    Min = 3, Max = 20, Default = antiBait.zWidth, Rounding = 1, Suffix = " st",
    Callback = function(value)
      antiBait.zWidth = value
      v2.set("abBaitZWidth", value)
    end,
  })
  baitBox:AddToggle("BaitPredict", {
    Text = "Predictive Range",
    Tooltip = "Skips the block when the killer will still be far at the moment of the hit.",
    Default = antiBait.predict,
    Callback = function(value)
      antiBait.predict = value and true or false
      v2.set("abBaitPredict", antiBait.predict)
    end,
  })
  baitBox:AddDivider()
  baitBox:AddSlider("BlockHumanize", {
    Text = "Reaction Jitter",
    Tooltip = "Random extra timing so blocks look human.",
    Min = 0, Max = 120, Default = antiBait.humanize, Rounding = 0, Suffix = " ms",
    Callback = function(value)
      antiBait.humanize = value
      v2.set("abHumanize", value)
    end,
  })
  baitBox:AddSlider("BlockMiss", {
    Text = "Miss Chance",
    Tooltip = "Chance to skip a block on purpose.",
    Min = 0, Max = 40, Default = antiBait.miss, Rounding = 0, Suffix = " %",
    Callback = function(value)
      antiBait.miss = value
      v2.set("abMiss", value)
    end,
  })
  baitBox:AddToggle("BaitWall", {
    Text = "Wall Check",
    Tooltip = "Skips the block when a wall is between you and the killer.",
    Default = antiBait.wall,
    Callback = function(value)
      antiBait.wall = value and true or false
      v2.set("abBaitWall", antiBait.wall)
    end,
  })
end

local uiRepaint
task.delay(0.6, function()
  uiBoot = false
end)

function csUnloadAll(lydo)
  local n = 0
  _G.__CS_KILLED = true
  __PLUS_GEN_ALIVE = false
  oceanUI.stop()
  v33 = false

  rawset(_G, "__CS_ESP_T", nil)
  rawset(_G, "__CS_GEN_OPACITY", nil)
  pcall(function() if _G.CS_ESP_SHUTDOWN then _G.CS_ESP_SHUTDOWN() n += 1 end end)
  pcall(function() if _G.CS_ABS then _G.CS_ABS.stop() n += 1 end end)
  pcall(function() if _G.CS_DODGE then _G.CS_DODGE.stop() n += 1 end end)
  pcall(function() if _G.CS_NOLI then _G.CS_NOLI.stop() n += 1 end end)
  pcall(function() if _G.CS_NOS_AZ and _G.CS_NOS_AZ.stop then _G.CS_NOS_AZ.stop() n += 1 end end)
  pcall(function() if _G.CS_COMBAT_EXT then _G.CS_COMBAT_EXT.stop() n += 1 end end)
  pcall(function() if _G.CS_HDEC and _G.CS_HDEC.stop then _G.CS_HDEC.stop() n += 1 end end)
  pcall(function() if _G.__CS_CAM_RELEASE then _G.__CS_CAM_RELEASE() n += 1 end end)
  pcall(function() if _G.CS_OBJ and _G.CS_OBJ.shutdown then _G.CS_OBJ.shutdown() n += 1 end end)
  pcall(function() if _G.CS_ITEM_MAP and _G.CS_ITEM_MAP.shutdown then _G.CS_ITEM_MAP.shutdown() n += 1 end end)
  pcall(function() if _G.CS_PROJ and _G.CS_PROJ.shutdown then _G.CS_PROJ.shutdown() n += 1 end end)
  pcall(function() if _G.CS_WINDUP and _G.CS_WINDUP.shutdown then _G.CS_WINDUP.shutdown() n += 1 end end)
  pcall(function() if _G.CS_HUD and _G.CS_HUD.shutdown then _G.CS_HUD.shutdown() n += 1 end end)
  pcall(function() if _G.CS_GFX and _G.CS_GFX.shutdown then _G.CS_GFX.shutdown() n += 1 end end)
  pcall(function() if type(StopESPSystem) == "function" then StopESPSystem() n += 1 end end)
  pcall(function()
    if stamCore then
      if stamCore.stop then stamCore.stop() end
      if stamCore.viewStop then stamCore.viewStop() end
      if stamCore.mgmtStop then stamCore.mgmtStop() end
      if stamCore.noPenStop then stamCore.noPenStop() end
      n += 1
    end
  end)
  pcall(function()
    if genA743 then
      genA743.flow.on = false
      genA743.lock.on = false
      genA743.conn.on = false
      if genA743.gearSolve then genA743.gearSolve.on = false end
      if genA743.gearStop then genA743.gearStop() end
      if genA743.restoreHooks then genA743.restoreHooks() end
      n += 1
    end
  end)

  pcall(function() if _G.__CS_HARVEST_STOP then _G.__CS_HARVEST_STOP() n += 1 end end)
  pcall(function() if _G.__CS_AUTOPUNCH_STOP then _G.__CS_AUTOPUNCH_STOP() n += 1 end end)
  rawset(_G, "__CS_AUTOPUNCH_SYNC", nil)
  pcall(stopHDTNow)
  rawset(_G, "__CS_SYNC_AB_EARS", nil)
  pcall(function() if a724MainCharConn then a724MainCharConn:Disconnect() a724MainCharConn = nil n += 1 end end)
  pcall(function() if a742uVisConn then a742uVisConn:Disconnect() a742uVisConn = nil n += 1 end end)
  pcall(function() if a724AimConn then a724AimConn:Disconnect() a724AimConn = nil n += 1 end end)
  pcall(function() if a742pHeart then a742pHeart:Disconnect() a742pHeart = nil n += 1 end end)
  pcall(function() if a742jBeganConn then a742jBeganConn:Disconnect() a742jBeganConn = nil end end)
  pcall(function() if a742jConn then a742jConn:Disconnect() a742jConn = nil n += 1 end end)
  pcall(function() if a655EarConn then a655EarConn:Disconnect() a655EarConn = nil n += 1 end end)
  pcall(function() if a665UiKey then a665UiKey:Disconnect() a665UiKey = nil end end)
  pcall(function() if connect then connect:Disconnect() connect = nil end end)
  pcall(function() if clearKillerSoundConns then clearKillerSoundConns() n += 1 end end)
  if a655FolderConns then
    for i = #a655FolderConns, 1, -1 do
      local fc = a655FolderConns[i]
      a655FolderConns[i] = nil
      pcall(function() fc:Disconnect() end)
    end
  end
  for k9, c9 in pairs(animEarConns) do pcall(function() c9:Disconnect() end) pcall(function() k9:SetAttribute("__A641_ANIM_EAR", nil) end) end
  table.clear(animEarConns)
  for _, c9s in pairs(a742pSndConns) do pcall(function() c9s:Disconnect() end) end
  for _, c9c in pairs(a742pCharConns) do pcall(function() c9c:Disconnect() end) end
  table.clear(a742pSndConns)
  table.clear(a742pCharConns)
  table.clear(a742pSndTouch)

  table.clear(a724RotLocks)
  a724RotLocked = false
  if walkSpeed3 then
    pcall(function() if humanoid then humanoid.AutoRotate = true end end)
    walkSpeed3, jumpPower, autoRotate2 = nil, nil, nil
  end
  pcall(function() if _G.CS_CHARGE and _G.CS_CHARGE.stop then _G.CS_CHARGE.stop() n += 1 end end)
  chargeAim, chargeCamSteer, autoCharge = false, false, false
  pcall(function()
    local cc = localPlayer.Character
    local hh = cc and cc:FindFirstChildOfClass("Humanoid")
    if hh then
      hh.AutoRotate = true
      pcall(function() hh:Move(Vector3.zero) end)
    end
  end)
  autoBlock, autoPunch, aimPunch, hdtKeo = false, false, false, false
  a742pZExpOn, a742pAntiSpinOn, a742pPreviewOn, a742pShowWire = false, false, false, false
  pcall(function() if a742pSetPreview then a742pSetPreview(false) end end)
  default = false
  pcall(f18)

  pcall(function() if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.clearConeWatchers then _G.__CS_BLK_LOG.clearConeWatchers() end end)
  pcall(function() if _G.__CS_BLK_LOG and _G.__CS_BLK_LOG.clear then _G.__CS_BLK_LOG.clear() end end)
  rawset(_G, "__CS_BLK_LOG", nil)
  pcall(function() if a742pClearBoxes then a742pClearBoxes() end end)
  pcall(function() if a742pFolder then a742pFolder:Destroy() end end)
  pcall(function() if visFolder then visFolder:Destroy() end end)
  pcall(function() if a742jGui then a742jGui:Destroy() a742jGui = nil end end)

  rawset(_G, "__CS_DOM_PURGE", nil)

  rawset(_G, "__A723_TOKEN", {})
  rawset(_G, "__CS_BOOT_N", nil)
  rawset(_G, "__CS_UNLOAD", nil)
  rawset(_G, "__CS_PLUS_SHUTDOWN", nil)
  Host.mute("[CS] fully unloaded (reason: " .. tostring(lydo or "manual") .. ", items=" .. n .. ")")
  return "CS_UNLOAD: stopped " .. n .. " subsystems"
end

rawset(_G, "__CS_UNLOAD", csUnloadAll)
rawset(_G, "__CS_PLUS_SHUTDOWN", csUnloadAll)
rawset(_G, "CS_KILLALL", csUnloadAll)



table.insert(Host.cleanup, csUnloadAll)

end

-- Module: sixer.
local function sixerModule(...)
local Host = ...
local require = Host.require
local prevUnload = rawget(_G, "__SIXER_AUTOBITE_UNLOAD")
if type(prevUnload) == "function" then
	pcall(prevUnload, "Replaced by a new instance")
end

local Workspace = game:GetService("Workspace")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer

local CONFIG = {
	ENABLED = false,
	BODY_AIMBOT = true,
	HOLD_DURATION_SEC = 2.50,
	AIM_EXTRA_WINDOW_SEC = 0.55,
	AIM_MAX_RANGE = 22.0,
	PREDICTION_SPEED = 42.0,
	MAX_LEAD_SEC = 0.20,
	COOLDOWN_SEC = 5.0,
	ONLY_AS_SIXER = true,
	KEY_OVERRIDE = "Auto",
}

local active = true
local connections = {}
local buttonConns = {}
local hookedContainer = nil

local state = {
	isHolding = false,
	synthetic = false,
	heldBtn = nil,
	heldVk = nil,
	heldMouse = nil,
	userType = nil,
	mouseBtn = nil,
	keyCode = nil,
	vk = nil,
	userDown = false,
	lastTriggerAt = 0,
	aimBound = false,
	aimUntil = 0,
	lockedTarget = nil,
	rotLocked = false,
}

local AIM_STEP_NAME = "SixerAutoBite_BodyAim"

local function notify(title, message)
	Host.notify(title, message)
end

local function clearList(list)
	for i = #list, 1, -1 do
		local connection = list[i]
		list[i] = nil

		pcall(function()
			connection:Disconnect()
		end)
	end
end

local function isLocalSixer(character)
	if not CONFIG.ONLY_AS_SIXER then
		return true
	end

	character = character or LocalPlayer.Character

	if not (character and character.Parent and character.Parent.Name == "Killers") then
		return false
	end

	local name = tostring(
		character:GetAttribute("CharacterName")
		or character:GetAttribute("ActorDisplayName")
		or character.Name
	)

	local normalized = name:gsub("^[!#]", ""):lower()

	return normalized == "sixer"
		or normalized == "guest666"
		or normalized == "guest 666"
end

local VK_BY_CHAR = {}
for code = 0x41, 0x5A do
	VK_BY_CHAR[string.char(code)] = code
end
for digit = 0, 9 do
	VK_BY_CHAR[tostring(digit)] = 0x30 + digit
end

local DIGIT_NAMES = { "Zero", "One", "Two", "Three", "Four", "Five", "Six", "Seven", "Eight", "Nine" }

---Convert a single character into a KeyCode and virtual key.
local function charToKey(text)
	local char = tostring(text or ""):upper()
	if char == "SPACE" then
		return Enum.KeyCode.Space, 0x20
	end

	local vk = VK_BY_CHAR[char]
	if not vk then
		return nil, nil
	end

	local name = char:match("%d") and DIGIT_NAMES[tonumber(char) + 1] or char
	local ok, keyCode = pcall(function()
		return Enum.KeyCode[name]
	end)

	if not ok then
		return nil, nil
	end

	return keyCode, vk
end

---Read the keybind hint shown on the ability button.
local function resolveKey(container)
	if CONFIG.KEY_OVERRIDE == "LMB" then
		return nil, nil, Enum.UserInputType.MouseButton1, 1
	elseif CONFIG.KEY_OVERRIDE == "RMB" then
		return nil, nil, Enum.UserInputType.MouseButton2, 2
	elseif CONFIG.KEY_OVERRIDE ~= "Auto" then
		return charToKey(CONFIG.KEY_OVERRIDE)
	end

	if not container then
		return nil, nil
	end

	for _, descendant in ipairs(container:GetDescendants()) do
		if (descendant:IsA("TextLabel") or descendant:IsA("TextButton")) and descendant.Name ~= "CooldownTime" then
			local text = tostring(descendant.Text or ""):gsub("%s", "")
			if #text == 1 then
				local keyCode, vk = charToKey(text)
				if keyCode then
					return keyCode, vk
				end
			end
		end
	end

	return nil, nil
end

local function findNearestSurvivor(myPosition, maxDistance)
	local playersFolder = Workspace:FindFirstChild("Players")
	local survivorsFolder = playersFolder and playersFolder:FindFirstChild("Survivors")

	if not survivorsFolder then
		return nil
	end

	local closestTarget = nil
	local closestDistance = maxDistance

	for _, survivor in ipairs(survivorsFolder:GetChildren()) do
		if survivor:IsA("Model")
			and survivor ~= LocalPlayer.Character
			and not survivor:GetAttribute("Undetectable") then

			local root = survivor:FindFirstChild("HumanoidRootPart")
			local humanoid = survivor:FindFirstChildOfClass("Humanoid")

			if root and humanoid and humanoid.Health > 0 then
				local distance = (root.Position - myPosition).Magnitude

				if distance <= closestDistance then
					closestDistance = distance
					closestTarget = root
				end
			end
		end
	end

	return closestTarget
end

local function unlockRotation(humanoid)
	if not state.rotLocked then
		return
	end

	state.rotLocked = false

	humanoid = humanoid
		or (LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid"))

	if humanoid and humanoid.Parent then
		pcall(function()
			humanoid.AutoRotate = true
		end)
	end
end

local function stopBodyAim()
	if state.aimBound then
		state.aimBound = false

		pcall(function()
			RunService:UnbindFromRenderStep(AIM_STEP_NAME)
		end)
	end

	state.aimUntil = 0
	state.lockedTarget = nil

	unlockRotation(nil)
end

local function stepBodyAim()
	if not active or not CONFIG.BODY_AIMBOT or os.clock() > state.aimUntil then
		stopBodyAim()
		return
	end

	local character = LocalPlayer.Character

	if not isLocalSixer(character) then
		stopBodyAim()
		return
	end

	local root = character:FindFirstChild("HumanoidRootPart")
	local humanoid = character:FindFirstChildOfClass("Humanoid")

	if not (root and humanoid and humanoid.Health > 0) then
		stopBodyAim()
		return
	end

	local target = nil
	local lockedTarget = state.lockedTarget

	if lockedTarget and lockedTarget.Parent then
		local targetModel = lockedTarget.Parent
		local targetHumanoid = targetModel:FindFirstChildOfClass("Humanoid")

		if targetModel.Parent
			and targetModel.Parent.Name == "Survivors"
			and not targetModel:GetAttribute("Undetectable")
			and targetHumanoid
			and targetHumanoid.Health > 0
			and (lockedTarget.Position - root.Position).Magnitude <= CONFIG.AIM_MAX_RANGE then

			target = lockedTarget
		end
	end

	if not target then
		target = findNearestSurvivor(root.Position, CONFIG.AIM_MAX_RANGE)
		state.lockedTarget = target
	end

	if not target then
		unlockRotation(humanoid)
		return
	end

	local aimPosition = target.Position

	if CONFIG.PREDICTION_SPEED > 0 then
		local velocity = target.AssemblyLinearVelocity
		local horizontalVelocity = Vector3.new(velocity.X, 0, velocity.Z)

		if horizontalVelocity.Magnitude > 1.0 and horizontalVelocity.Magnitude < 90 then
			local distance = (aimPosition - root.Position).Magnitude
			local leadTime = math.clamp(
				distance / CONFIG.PREDICTION_SPEED,
				0.02,
				CONFIG.MAX_LEAD_SEC
			)

			aimPosition += horizontalVelocity * leadTime
		end
	end

	local direction = Vector3.new(
		aimPosition.X - root.Position.X,
		0,
		aimPosition.Z - root.Position.Z
	)

	if direction.Magnitude > 0.05 then
		state.rotLocked = true
		humanoid.AutoRotate = false

		pcall(function()
			root.AssemblyAngularVelocity = Vector3.zero
		end)

		root.CFrame = CFrame.lookAt(
			root.Position,
			Vector3.new(aimPosition.X, root.Position.Y, aimPosition.Z)
		)
	end
end

local function startBodyAim(duration)
	if not active or not CONFIG.BODY_AIMBOT then
		return
	end

	state.aimUntil = math.max(
		state.aimUntil,
		os.clock() + duration
	)

	stepBodyAim()

	if not state.aimBound and state.aimUntil > os.clock() then
		state.aimBound = true

		pcall(function()
			RunService:UnbindFromRenderStep(AIM_STEP_NAME)
			RunService:BindToRenderStep(
				AIM_STEP_NAME,
				Enum.RenderPriority.Character.Value + 5,
				stepBodyAim
			)
		end)
	end
end

local function releaseHold()
	local button = state.heldBtn
	local heldVk = state.heldVk
	local heldMouse = state.heldMouse
	state.heldBtn = nil
	state.heldVk = nil
	state.heldMouse = nil

	if heldMouse then
		pcall(heldMouse == 1 and mouse1release or mouse2release)
	end

	if heldVk and keyrelease then
		pcall(keyrelease, heldVk)
	end

	if button and type(firesignal) == "function" then
		state.synthetic = true

		pcall(function()
			if button.MouseButton1Up then
				firesignal(button.MouseButton1Up)
			end
		end)

		state.synthetic = false
	end

	state.isHolding = false
end

---Hold the ability input for the configured time.
local function pressHold(clickButton)
	state.synthetic = true

	local pressed = false
	local canKey = state.vk and keypress and keyrelease and (not isrbxactive or isrbxactive())

	if state.mouseBtn then
		local press = state.mouseBtn == 1 and mouse1press or mouse2press
		if press and (not isrbxactive or isrbxactive()) then
			pressed = pcall(press)
			if pressed then
				state.heldMouse = state.mouseBtn
			end
		end
	elseif canKey then
		pressed = pcall(keypress, state.vk)
		if pressed then
			state.heldVk = state.vk
		end
	end

	if not pressed and clickButton and type(firesignal) == "function" and clickButton.MouseButton1Down then
		pressed = pcall(function()
			firesignal(clickButton.MouseButton1Down)
		end)
		if pressed then
			state.heldBtn = clickButton
		end
	end

	task.delay(0.1, function()
		state.synthetic = false
	end)

	return pressed
end

local function triggerHoldAfterTap(clickButton)
	if not active or not CONFIG.ENABLED or state.isHolding then
		return
	end

	if not isLocalSixer(LocalPlayer.Character) then
		return
	end

	local now = os.clock()

	if now - state.lastTriggerAt < CONFIG.COOLDOWN_SEC then
		return
	end

	state.lastTriggerAt = now
	state.isHolding = true

	startBodyAim(CONFIG.HOLD_DURATION_SEC + CONFIG.AIM_EXTRA_WINDOW_SEC)

	task.spawn(function()
		local deadline = os.clock() + 0.15

		-- Wait for the user to let go of the tap.
		while state.userDown and os.clock() < deadline and active and state.isHolding do
			RunService.Heartbeat:Wait()
		end

		if not active or not CONFIG.ENABLED or not state.isHolding then
			releaseHold()
			return
		end

		-- Still held by the user, so only the aimbot is needed.
		if not state.userDown then
			if not pressHold(clickButton) then
				state.isHolding = false
				return
			end
		end

		local holdDeadline = os.clock() + CONFIG.HOLD_DURATION_SEC

		while active and state.isHolding and os.clock() < holdDeadline do
			local character = LocalPlayer.Character
			local humanoid = character and character:FindFirstChildOfClass("Humanoid")

			if not (isLocalSixer(character) and humanoid and humanoid.Health > 0) then
				break
			end

			RunService.Heartbeat:Wait()
		end

		releaseHold()
	end)
end

local function findCarvingSlashContainer()
	local playerGui = LocalPlayer and LocalPlayer:FindFirstChild("PlayerGui")
	local mainUI = playerGui and playerGui:FindFirstChild("MainUI")
	local abilityContainer = mainUI and mainUI:FindFirstChild("AbilityContainer")

	if not abilityContainer then
		return nil
	end

	local exact = abilityContainer:FindFirstChild("Carving Slash")
		or abilityContainer:FindFirstChild("CarvingSlash")

	if exact then
		return exact
	end

	for _, child in ipairs(abilityContainer:GetChildren()) do
		local name = child.Name:lower()

		if name:find("carving", 1, true)
			or name:find("eviscerat", 1, true)
			or name == "slash" then

			return child
		end

		local nameLabel = child:FindFirstChild("AbilityName")

		if nameLabel and nameLabel:IsA("TextLabel") then
			local text = tostring(nameLabel.Text or ""):lower()

			if text:find("carving", 1, true)
				or text:find("eviscerat", 1, true) then

				return child
			end
		end
	end

	return nil
end

local function bindCarvingSlash()
	if not active then
		return
	end

	local container = findCarvingSlashContainer()

	if not container then
		return
	end

	if hookedContainer == container and container.Parent ~= nil then
		return
	end

	clearList(buttonConns)
	hookedContainer = container

	local clickButton = container:IsA("GuiButton")
		and container
		or container:FindFirstChildWhichIsA("GuiButton", true)

	state.keyCode, state.vk, state.userType, state.mouseBtn = resolveKey(container)
	state.clickButton = clickButton

	if not clickButton and not state.keyCode and not state.userType then
		return
	end

	local function onUserTap()
		if not active
			or not CONFIG.ENABLED
			or state.synthetic
			or state.isHolding then

			return
		end

		triggerHoldAfterTap(clickButton)
	end

	state.onUserTap = onUserTap

	if clickButton then
		table.insert(
			buttonConns,
			clickButton.InputBegan:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.Touch
					or input.UserInputType == Enum.UserInputType.MouseButton1 then

					state.userDown = true
					onUserTap()
				end
			end)
		)

		table.insert(
			buttonConns,
			clickButton.InputEnded:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.Touch
					or input.UserInputType == Enum.UserInputType.MouseButton1 then

					state.userDown = false
				end
			end)
		)
	end

	table.insert(
		buttonConns,
		container.AncestryChanged:Connect(function(_, parent)
			if not parent and hookedContainer == container then
				hookedContainer = nil
				clearList(buttonConns)
			end
		end)
	)

end

local function unload(reason)
	if not active then
		return
	end

	active = false

	releaseHold()
	stopBodyAim()
	clearList(buttonConns)
	clearList(connections)

	hookedContainer = nil

	rawset(_G, "__SIXER_AUTOBITE_UNLOAD", nil)

	if not reason then
		notify("Sixer Auto Bite", "Disabled and restored.")
	end
end

local function inputMatches(input)
	if state.keyCode and input.KeyCode == state.keyCode then
		return true
	end

	return state.userType ~= nil and input.UserInputType == state.userType
end

table.insert(
	connections,
	UserInputService.InputBegan:Connect(function(input)
		if inputMatches(input) and not state.synthetic then
			if UserInputService:GetFocusedTextBox() then
				return
			end

			state.userDown = true

			if state.onUserTap then
				state.onUserTap()
			end
		end
	end)
)

table.insert(
	connections,
	UserInputService.InputEnded:Connect(function(input)
		if inputMatches(input) and not state.synthetic then
			state.userDown = false
		end
	end)
)

local playerGui = LocalPlayer:WaitForChild("PlayerGui", 10)

if playerGui then
	table.insert(
		connections,
		playerGui.DescendantAdded:Connect(function(descendant)
			if not active then
				return
			end

			local name = descendant.Name:lower()

			if name:find("carving", 1, true)
				or name:find("eviscerat", 1, true)
				or descendant.Name == "AbilityContainer" then

				task.defer(bindCarvingSlash)
			end
		end)
	)
end

table.insert(
	connections,
	LocalPlayer.CharacterAdded:Connect(function()
		if active then
			releaseHold()
			stopBodyAim()

			state.lastTriggerAt = 0

			task.delay(0.6, bindCarvingSlash)
		end
	end)
)

bindCarvingSlash()

rawset(_G, "__SIXER_AUTOBITE_UNLOAD", unload)

rawset(_G, "SIXER_AUTOBITE", {
	setEnabled = function(value)
		CONFIG.ENABLED = value == true

		if not CONFIG.ENABLED then
			releaseHold()
			stopBodyAim()
		end

		notify(
			"Sixer Auto Bite",
			CONFIG.ENABLED and "Enabled" or "Disabled"
		)
	end,

	setAimbot = function(value)
		CONFIG.BODY_AIMBOT = value == true

		if not CONFIG.BODY_AIMBOT then
			stopBodyAim()
		end
	end,

	setKey = function(value)
		CONFIG.KEY_OVERRIDE = tostring(value or "Auto")
		hookedContainer = nil
		task.defer(bindCarvingSlash)
	end,

	setHoldTime = function(seconds)
		CONFIG.HOLD_DURATION_SEC = math.clamp(
			tonumber(seconds) or 2.20,
			0.2,
			5.0
		)
	end,

	setCooldown = function(seconds)
		CONFIG.COOLDOWN_SEC = math.clamp(
			tonumber(seconds) or 5.0,
			0.5,
			60.0
		)
	end,

	unload = unload,
})



-- Killer tab controls for Sixer Auto Bite.
do
	local sixerApi = rawget(_G, "SIXER_AUTOBITE")
	local sixerBox = Host.Tabs.Killer:AddRightGroupbox("Auto Bite (Sixer)", "swords")

	sixerBox:AddToggle("sx_autobite", {
		Text = "Auto Bite",
		Default = false,
		Callback = function(value)
			sixerApi.setEnabled(value)
		end,
	})

	sixerBox:AddToggle("sx_bodyaim", {
		Text = "Body Aimbot",
		Default = CONFIG.BODY_AIMBOT,
		Callback = function(value)
			sixerApi.setAimbot(value)
		end,
	})

	sixerBox:AddDropdown("sx_key", {
		Text = "Ability Key",
		Values = { "Auto", "LMB", "RMB", "Space", "Q", "E", "R", "F", "Z", "X", "C", "V" },
		Default = 1,
		Callback = function(value)
			sixerApi.setKey(value)
		end,
	})

	sixerBox:AddSlider("sx_cooldown", {
		Text = "Cooldown",
		Min = 0.5,
		Max = 60,
		Rounding = 1,
		Default = CONFIG.COOLDOWN_SEC,
		Callback = function(value)
			sixerApi.setCooldown(value)
		end,
	})
end

table.insert(Host.cleanup, function()
	unload("YukiSaken unload")
end)

end

-- Module: itemReach.
local function itemReachModule(...)
local Host = ...
local require = Host.require
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local Config = {
	Enabled = false,
	ToggleKey = Enum.KeyCode.F5,
	MaxDistance = 23,
	DisableLineOfSight = true,
	ItemKeywords = {
		"medkit",
		"bloxy",
		"cola",
		"gear",
		"fruit",
	},
}

local originals = setmetatable({}, { __mode = "k" })
local connections = {}

local function matchesItemKeyword(text)
	local lower = string.lower(text)
	for _, keyword in ipairs(Config.ItemKeywords) do
		if string.find(lower, keyword, 1, true) then
			return true
		end
	end
	return false
end

local function isTargetItemInteractable(inst)
	if inst:IsA("ProximityPrompt") then
		if matchesItemKeyword(inst.ObjectText) or matchesItemKeyword(inst.ActionText) or matchesItemKeyword(inst.Name) then
			return true
		end
	elseif inst:IsA("ClickDetector") then
		if matchesItemKeyword(inst.Name) then
			return true
		end
	else
		return false
	end

	local curr = inst.Parent
	local depth = 0

	while curr and curr ~= Workspace and depth < 4 do
		if matchesItemKeyword(curr.Name) then
			return true
		end
		curr = curr.Parent
		depth += 1
	end

	return false
end

local function applyBoost(inst)
	if not Config.Enabled or not isTargetItemInteractable(inst) then
		return
	end

	if inst:IsA("ProximityPrompt") then
		if not originals[inst] then
			originals[inst] = {
				MaxActivationDistance = inst.MaxActivationDistance,
				RequiresLineOfSight = inst.RequiresLineOfSight,
			}
		end

		inst.MaxActivationDistance = Config.MaxDistance

		if Config.DisableLineOfSight then
			inst.RequiresLineOfSight = false
		end

	elseif inst:IsA("ClickDetector") then
		if not originals[inst] then
			originals[inst] = {
				MaxActivationDistance = inst.MaxActivationDistance,
			}
		end

		inst.MaxActivationDistance = Config.MaxDistance
	end
end

local function restoreAll()
	for inst, backup in pairs(originals) do
		if inst and inst.Parent then
			if inst:IsA("ProximityPrompt") then
				inst.MaxActivationDistance = backup.MaxActivationDistance

				if backup.RequiresLineOfSight ~= nil then
					inst.RequiresLineOfSight = backup.RequiresLineOfSight
				end

			elseif inst:IsA("ClickDetector") then
				inst.MaxActivationDistance = backup.MaxActivationDistance
			end
		end
	end

	table.clear(originals)
end

local function scanWorkspace()
	for _, desc in ipairs(Workspace:GetDescendants()) do
		if desc:IsA("ProximityPrompt") or desc:IsA("ClickDetector") then
			applyBoost(desc)
		end
	end
end

scanWorkspace()

table.insert(connections, Workspace.DescendantAdded:Connect(function(desc)
	if desc:IsA("ProximityPrompt") or desc:IsA("ClickDetector") then
		task.defer(applyBoost, desc)
	end
end))

local env = (getgenv and getgenv()) or _G

if type(env.__ItemReachCleanup) == "function" then
	pcall(env.__ItemReachCleanup)
end

env.__ItemReachCleanup = function()
	for _, conn in ipairs(connections) do
		conn:Disconnect()
	end

	table.clear(connections)
	restoreAll()
end


-- Items tab controls for Item Reach.
do
	local reachBox = Host.Tabs.Items:AddLeftGroupbox("Item Reach", "package")

	reachBox:AddToggle("ir_enabled", {
		Text = "Item Reach",
		Default = Config.Enabled,
		Callback = function(value)
			Config.Enabled = value
			if value then
				scanWorkspace()
			else
				restoreAll()
			end
		end,
	})

	reachBox:AddSlider("ir_distance", {
		Text = "Max Distance",
		Min = 5,
		Max = 60,
		Rounding = 0,
		Default = Config.MaxDistance,
		Callback = function(value)
			Config.MaxDistance = value
			if Config.Enabled then
				scanWorkspace()
			end
		end,
	})

	reachBox:AddToggle("ir_nolos", {
		Text = "Ignore Line Of Sight",
		Default = Config.DisableLineOfSight,
		Callback = function(value)
			Config.DisableLineOfSight = value
			restoreAll()
			if Config.Enabled then
				scanWorkspace()
			end
		end,
	})
end

table.insert(Host.cleanup, function()
	if type(env.__ItemReachCleanup) == "function" then
		pcall(env.__ItemReachCleanup)
	end
end)

end

-- Module: cs.
local function csModule(...)
local Host = ...
local Lib = Host.Lib

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")
local workspaceService = game:GetService("Workspace")

-- State.
local localPlayer = playersService.LocalPlayer
local alive = true
local connections = {}
local lastFired = {}
local aimState = { untilTime = 0, target = nil, conn = nil, restoreRotate = nil, predict = 0, spinStart = 0, spinEnd = 0, spinYaw = 0 }
local config = {
	coinFlip = false,
	shootAimbot = false,
	shot360 = false,
	spinTime = 0.5,
	chancePredict = 0.1,
	chanceAimTime = 1.2,
	autoSlash = false,
	slashRange = 10,
	slashPredict = 0.1,
	slashAimbot = false,
	slashAimTime = 0.4,
	autoChicken = false,
	chickenBelow = 60,
	antiStun = false,
	antiLanding = false,
}

local remote
pcall(function()
	remote = replicatedStorage.Modules.Network.Network:FindFirstChild("RemoteEvent")
end)

---Track a connection so it is cleaned up on unload.
---@param connection RBXScriptConnection
---@return RBXScriptConnection
local function track(connection)
	table.insert(connections, connection)
	return connection
end

---Check whether the local character is the given survivor.
---@param name string
---@return boolean
local function isRole(name)
	local character = localPlayer.Character
	if not character then
		return false
	end

	local base = tostring(character:GetAttribute("CharacterName") or character.Name):gsub("^[!#]", ""):lower()
	if base:sub(1, #name) == name:lower() then
		return true
	end

	-- Fallback: the character model name may differ, so check the HUD abilities.
	local abilityByRole = { noob = "SlateskinPotion", ["007n7"] = "Clone" }
	local wanted = abilityByRole[name:lower()]
	if not wanted then
		return false
	end

	local playerGui = localPlayer:FindFirstChild("PlayerGui")
	local mainUi = playerGui and playerGui:FindFirstChild("MainUI")
	local container = mainUi and mainUi:FindFirstChild("AbilityContainer")
	return container ~= nil and container:FindFirstChild(wanted) ~= nil
end

---Return the local humanoid root part and humanoid when alive.
local function getSelf()
	local character = localPlayer.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	if root and humanoid and humanoid.Health > 0 then
		return character, root, humanoid
	end
	return nil
end

---Fire an actor ability through the game remote.
---@param name string
local function fireAbility(name)
	if not remote then
		return
	end

	remote:FireServer("UseActorAbility", { name })
end

---Read an ability name out of a UseActorAbility payload.
local function readAbilityName(first, payload)
	if first ~= "UseActorAbility" or type(payload) ~= "table" then
		return nil
	end

	local value = payload[1]
	if type(value) == "string" then
		return value
	end

	if typeof(value) == "buffer" then
		local ok, text = pcall(buffer.tostring, value)
		if ok then
			return text:sub(6)
		end
	end

	return nil
end

---Whether the ability button on the HUD is off cooldown.
---@param name string
---@return boolean
local function abilityReady(name)
	local playerGui = localPlayer:FindFirstChild("PlayerGui")
	local mainUi = playerGui and playerGui:FindFirstChild("MainUI")
	local container = mainUi and mainUi:FindFirstChild("AbilityContainer")
	if not container then
		return true
	end

	local wanted = name:lower()
	for _, child in ipairs(container:GetChildren()) do
		if child.Name:lower():gsub("[^%w]", "") == wanted then
			local label = child:FindFirstChild("CooldownTime", true)
			if label and label.Visible then
				local seconds = tonumber(tostring(label.Text):match("[%d%.]+"))
				if seconds and seconds > 0 then
					return false
				end
			end
			return true
		end
	end

	return true
end

---Collect living killers.
---@return table
local function getKillers()
	local list = {}
	local players = workspaceService:FindFirstChild("Players")
	local folder = players and players:FindFirstChild("Killers")
	if not folder then
		return list
	end

	for _, killer in ipairs(folder:GetChildren()) do
		local root = killer:FindFirstChild("HumanoidRootPart")
		local humanoid = killer:FindFirstChildOfClass("Humanoid")
		if root and humanoid and humanoid.Health > 0 then
			table.insert(list, { model = killer, root = root })
		end
	end

	return list
end

---Pick the closest killer, optionally limited to the camera's front arc.
---@param maxRange number
---@param frontOnly boolean
---@param predict number
---@return table?
local function pickKiller(maxRange, frontOnly, predict)
	local _, root = getSelf()
	if not root then
		return nil
	end

	local camera = workspaceService.CurrentCamera
	local look = camera and camera.CFrame.LookVector or root.CFrame.LookVector
	local flatLook = Vector3.new(look.X, 0, look.Z)
	flatLook = flatLook.Magnitude > 0.01 and flatLook.Unit or root.CFrame.LookVector

	local best, bestDist = nil, math.huge
	for _, entry in ipairs(getKillers()) do
		local point = entry.root.Position + entry.root.AssemblyLinearVelocity * predict
		local offset = point - root.Position
		local dist = offset.Magnitude
		if dist <= maxRange and dist < bestDist then
			local flat = Vector3.new(offset.X, 0, offset.Z)
			if not frontOnly or (flat.Magnitude > 0.01 and flat.Unit:Dot(flatLook) >= 0.5) then
				best, bestDist = entry, dist
			end
		end
	end

	return best
end

---Stop the aim lock and give rotation back.
local function stopAim()
	if aimState.conn then
		aimState.conn:Disconnect()
		aimState.conn = nil
	end

	aimState.target = nil

	local _, _, humanoid = getSelf()
	if humanoid then
		humanoid.AutoRotate = aimState.restoreRotate ~= false
	end
	aimState.restoreRotate = nil
	aimState.untilTime = 0
end

---Turn the character toward the locked target.
local function stepAim()
	local _, root = getSelf()
	local target = aimState.target
	if not root or not target or not target.Parent or os.clock() >= aimState.untilTime then
		stopAim()
		return
	end

	local now = os.clock()
	if now < aimState.spinEnd then
		-- Full turn first, then the lock below takes over.
		local alpha = (now - aimState.spinStart) / math.max(aimState.spinEnd - aimState.spinStart, 0.01)
		root.CFrame = CFrame.new(root.Position) * CFrame.Angles(0, aimState.spinYaw + alpha * math.pi * 2, 0)
		return
	end

	local point = target.Position + target.AssemblyLinearVelocity * aimState.predict
	local flat = Vector3.new(point.X, root.Position.Y, point.Z)
	if (flat - root.Position).Magnitude > 0.05 then
		root.CFrame = CFrame.lookAt(root.Position, flat)
	end
end

---Lock the character onto a killer for a short time.
---@param entry table
---@param duration number
---@param predict number
---@param spinTime number?
local function startAim(entry, duration, predict, spinTime)
	local _, _, humanoid = getSelf()
	if not humanoid or not entry then
		return
	end

	if aimState.restoreRotate == nil then
		aimState.restoreRotate = humanoid.AutoRotate
	end

	humanoid.AutoRotate = false
	aimState.target = entry.root
	aimState.predict = predict
	local now = os.clock()
	aimState.spinStart, aimState.spinEnd = now, now
	if spinTime and spinTime > 0 then
		local _, root = getSelf()
		local look = root.CFrame.LookVector
		aimState.spinYaw = math.atan2(-look.X, -look.Z)
		-- The turn happens inside the ability time and always leaves room to aim.
		aimState.spinEnd = now + math.min(spinTime, math.max(duration - 0.3, 0.05))
	end
	aimState.untilTime = now + duration

	-- Face the target right now so the shot leaves in that direction.
	stepAim()

	if not aimState.conn then
		aimState.conn = runService.RenderStepped:Connect(stepAim)
	end
end

---Current ping in seconds.
local function getPing()
	local ok, value = pcall(function()
		return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
	end)
	return ok and type(value) == "number" and math.clamp(value / 1000, 0, 0.5) or 0.1
end

---Keep the aim a little longer so the server still reads the right direction.
local function holdAimAfterShot()
	if aimState.target then
		aimState.untilTime = os.clock() + 0.35 + getPing()
		stepAim()
	end
end

local lastHandled = { time = 0, name = "" }
local AIM_GUN_ID = "133491532453922"

---Start the Chance aim lock for the One Shot ability.
local function startChanceShot()
	if os.clock() < aimState.untilTime then
		return
	end

	local entry = pickKiller(100, false, config.chancePredict)
	if entry then
		startAim(entry, config.chanceAimTime, config.chancePredict, config.shot360 and config.spinTime or nil)
	end
end

---Called when the game itself uses an ability.
---@param name string
local function onUserAbility(name)
	local now = os.clock()
	if now - lastHandled.time < 0.03 and lastHandled.name == name then
		return
	end

	lastHandled = { time = now, name = name }

	if name == "Shoot" and isRole("Chance") and (config.shootAimbot or config.shot360) then
		startChanceShot()
	elseif name == "Slash" and isRole("Shedletsky") and config.slashAimbot then
		local entry = pickKiller(40, false, config.slashPredict)
		if entry then
			startAim(entry, config.slashAimTime, config.slashPredict)
		end
	end
end

---Inspect a FireServer call made by the game.
local function inspectFire(...)
	local first, payload = ...
	if type(first) == "string" and first:find("ChanceFireShot", 1, true) then
		pcall(holdAimAfterShot)
		return
	end

	local name = readAbilityName(first, payload)
	if name then
		pcall(onUserAbility, name)
	end
end

-- Watch the abilities the player uses.
if remote and hookmetamethod then
	local oldNamecall
	oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
		local method = getnamecallmethod()

		if alive and method == "FireServer" and rawequal(self, remote) and not checkcaller() then
			inspectFire(...)

			-- Our own method calls overwrite the namecall method, so put it back.
			setnamecallmethod(method)
		end

		return oldNamecall(self, ...)
	end))
end

-- The One Shot windup animation marks the real start and end of the ability.
local function watchAnimator(character)
	local humanoid = character:WaitForChild("Humanoid", 5)
	local animator = humanoid and humanoid:WaitForChild("Animator", 5)
	if not animator then
		return
	end

	track(animator.AnimationPlayed:Connect(function(animTrack)
		local animation = animTrack.Animation
		if not alive or not animation or not tostring(animation.AnimationId):find(AIM_GUN_ID, 1, true) then
			return
		end

		if not (isRole("Chance") and (config.shootAimbot or config.shot360)) then
			return
		end

		startChanceShot()

		animTrack.Stopped:Once(function()
			if alive then
				holdAimAfterShot()
			end
		end)
	end))
end

track(localPlayer.CharacterAdded:Connect(function(character)
	task.spawn(watchAnimator, character)
end))

if localPlayer.Character then
	task.spawn(watchAnimator, localPlayer.Character)
end

-- Automation loop.
local accumulator = 0
track(runService.Heartbeat:Connect(function(delta)
	accumulator += delta
	if accumulator < 0.05 then
		return
	end
	accumulator = 0

	local now = os.clock()
	local _, root, humanoid = getSelf()
	if not root then
		return
	end

	if config.coinFlip and isRole("Chance") and now - (lastFired.CoinFlip or 0) > 1 and abilityReady("CoinFlip") then
		lastFired.CoinFlip = now
		fireAbility("CoinFlip")
	end

	if config.autoSlash and isRole("Shedletsky") and now - (lastFired.Slash or 0) > 0.6 and abilityReady("Slash") then
		local entry = pickKiller(config.slashRange, false, config.slashPredict)
		if entry then
			lastFired.Slash = now
			if config.slashAimbot then
				startAim(entry, config.slashAimTime, config.slashPredict)
			end
			fireAbility("Slash")
		end
	end

	if config.autoChicken and isRole("Shedletsky") and now - (lastFired.FriedChicken or 0) > 1 and abilityReady("FriedChicken") then
		if humanoid.Health / math.max(humanoid.MaxHealth, 1) * 100 <= config.chickenBelow then
			lastFired.FriedChicken = now
			fireAbility("FriedChicken")
		end
	end
end))

-- Anti Stun: clear the stun status the moment the server adds it.
if remote then
	local knockUntil = 0

	track(remote.OnClientEvent:Connect(function(kind, data)
		if not config.antiStun then
			return
		end

		if kind == 3 and type(data) == "table" and data[1] == "Stunned" then
			task.defer(function()
				if alive and config.antiStun then
					firesignal(remote.OnClientEvent, 5, { "Stunned" })
				end
			end)
		elseif kind == "KB" then
			knockUntil = os.clock() + 0.3
		end
	end))

	-- Cancel the horizontal push of a knockback.
	track(runService.Heartbeat:Connect(function()
		if not config.antiStun or os.clock() > knockUntil then
			return
		end

		local _, root = getSelf()
		if root then
			local velocity = root.AssemblyLinearVelocity
			root.AssemblyLinearVelocity = Vector3.new(0, velocity.Y, 0)
		end
	end))
end

-- Anti Slow on Landing: the game skips the slowdown when this attribute is set.
local landingAccumulator = 0
track(runService.Heartbeat:Connect(function(delta)
	if not config.antiLanding then
		return
	end

	landingAccumulator += delta
	if landingAccumulator < 0.1 then
		return
	end
	landingAccumulator = 0

	local character = localPlayer.Character
	if not character then
		return
	end

	if character:GetAttribute("NoFallSlow") ~= true then
		character:SetAttribute("NoFallSlow", true)
	end

	local slow = character:FindFirstChild("FallSlowness", true)
	if slow then
		slow:Destroy()
	end
end))

-- Survivors tab: Chance and Shedletsky panels, shown by the survivor selector.
local survTab = Host.Tabs.Survivors
Host.survPanels = Host.survPanels or {}

do
	local chanceBox = survTab:AddLeftTabbox("Chance")
	local gun = chanceBox:AddTab("Chance")

	gun:AddToggle("cs_coinFlip", {
		Text = "Auto Coin Flip",
		Default = false,
		Callback = function(value)
			config.coinFlip = value
		end,
	})
	gun:AddToggle("cs_shootAimbot", {
		Text = "Shoot Aimbot",
		Tooltip = "Locks your aim on the closest killer while One Shot is active.",
		Default = false,
		Callback = function(value)
			config.shootAimbot = value
		end,
	})
	gun:AddToggle("cs_shot360", {
		Text = "360 Shot",
		Tooltip = "Spins a full 360 turn during One Shot, then locks on the closest killer.",
		Default = false,
		Callback = function(value)
			config.shot360 = value
		end,
	})
	gun:AddSlider("cs_spinTime", {
		Text = "360 Spin Time",
		Min = 0.1,
		Max = 0.8,
		Default = config.spinTime,
		Rounding = 2,
		Suffix = " s",
		Callback = function(value)
			config.spinTime = value
		end,
	})
	gun:AddSlider("cs_chancePredict", {
		Text = "Prediction",
		Min = 0,
		Max = 0.5,
		Default = config.chancePredict,
		Rounding = 2,
		Suffix = " s",
		Callback = function(value)
			config.chancePredict = value
		end,
	})
	gun:AddSlider("cs_chanceAim", {
		Text = "Aim Duration",
		Tooltip = "Time the aim stays locked after One Shot starts. The shot leaves about 0.9s in.",
		Min = 0.5,
		Max = 2.5,
		Default = config.chanceAimTime,
		Rounding = 2,
		Suffix = " s",
		Callback = function(value)
			config.chanceAimTime = value
		end,
	})

	local shedBox = survTab:AddLeftTabbox("Shedletsky")
	local sword = shedBox:AddTab("Shedletsky")

	sword:AddToggle("cs_autoSlash", {
		Text = "Auto Slash",
		Default = false,
		Callback = function(value)
			config.autoSlash = value
		end,
	})
	sword:AddSlider("cs_slashRange", {
		Text = "Slash Range",
		Min = 4,
		Max = 25,
		Default = config.slashRange,
		Rounding = 1,
		Suffix = " st",
		Callback = function(value)
			config.slashRange = value
		end,
	})
	sword:AddSlider("cs_slashPredict", {
		Text = "Prediction",
		Min = 0,
		Max = 0.5,
		Default = config.slashPredict,
		Rounding = 2,
		Suffix = " s",
		Callback = function(value)
			config.slashPredict = value
		end,
	})
	sword:AddToggle("cs_slashAimbot", {
		Text = "Slash Aimbot",
		Default = false,
		Callback = function(value)
			config.slashAimbot = value
		end,
	})
	sword:AddSlider("cs_slashAim", {
		Text = "Slash Aimbot Duration",
		Min = 0.1,
		Max = 1.5,
		Default = config.slashAimTime,
		Rounding = 2,
		Suffix = " s",
		Callback = function(value)
			config.slashAimTime = value
		end,
	})
	sword:AddToggle("cs_autoChicken", {
		Text = "Auto Eat Chicken",
		Default = false,
		Callback = function(value)
			config.autoChicken = value
		end,
	})
	sword:AddSlider("cs_chickenBelow", {
		Text = "Eat Below HP",
		Min = 10,
		Max = 100,
		Default = config.chickenBelow,
		Rounding = 0,
		Suffix = " %",
		Callback = function(value)
			config.chickenBelow = value
		end,
	})

	Host.survPanels.Chance = { tabbox = chanceBox, first = gun }
	Host.survPanels.Shedletsky = { tabbox = shedBox, first = sword }

	if Host.survRefresh then
		Host.survRefresh()
	end
end

-- Anti tab.
do
	local generalBox = Host.Tabs.Anti:AddRightGroupbox("Anti Stun & Landing", "shield")

	generalBox:AddToggle("cs_antiStun", {
		Text = "Anti Stun",
		Default = false,
		Callback = function(value)
			config.antiStun = value
		end,
	})
	generalBox:AddToggle("cs_antiLanding", {
		Text = "Anti Slow on Landing",
		Default = false,
		Callback = function(value)
			config.antiLanding = value
			if not value then
				local character = localPlayer.Character
				if character then
					character:SetAttribute("NoFallSlow", nil)
				end
			end
		end,
	})
end

table.insert(Host.cleanup, function()
	alive = false
	config.antiLanding = false
	stopAim()

	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end

	local character = localPlayer.Character
	if character then
		pcall(function()
			character:SetAttribute("NoFallSlow", nil)
		end)
	end
end)

end

-- Module: extra.
local function extraModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")
local workspaceService = game:GetService("Workspace")

-- State.
local localPlayer = playersService.LocalPlayer
local alive = true
local connections = {}
local RENDER_NAME = "YukiSaken1x4Aim"

---Keep a connection so it is disconnected on unload.
local function track(connection)
	table.insert(connections, connection)
	return connection
end

-- Intelligent Render: hide the lobby while playing a round.
local lobbyState = { enabled = false, hidden = nil, parent = nil }

local function findLobby()
	if lobbyState.hidden then
		return lobbyState.hidden
	end

	local direct = workspaceService:FindFirstChild("Lobby")
	if direct then
		return direct
	end

	local map = workspaceService:FindFirstChild("Map")
	return map and map:FindFirstChild("Lobby")
end

local function restoreLobby()
	local lobby, parent = lobbyState.hidden, lobbyState.parent
	lobbyState.hidden, lobbyState.parent = nil, nil

	if lobby and parent and (parent.Parent ~= nil or parent == workspaceService) then
		pcall(function()
			lobby.Parent = parent
		end)
	end
end

local function isPlayingInMatch()
	local character = localPlayer.Character
	local parent = character and character.Parent
	if not (parent and (parent.Name == "Survivors" or parent.Name == "Killers")) then
		return false
	end

	local humanoid = character:FindFirstChildOfClass("Humanoid")
	return humanoid ~= nil and humanoid.Health > 0
end

local function syncLobby()
	if not lobbyState.enabled or not isPlayingInMatch() then
		restoreLobby()
		return
	end

	if lobbyState.hidden then
		return
	end

	local lobby = findLobby()
	if lobby and lobby.Parent then
		lobbyState.hidden, lobbyState.parent = lobby, lobby.Parent
		pcall(function()
			lobby.Parent = nil
		end)
	end
end

local lobbyTimer = 0
track(runService.Heartbeat:Connect(function(delta)
	lobbyTimer += delta
	if lobbyTimer < 0.4 then
		return
	end
	lobbyTimer = 0
	syncLobby()
end))

-- Anti Invisible.
local invis = { enabled = false, tracked = {}, connections = {} }
local INVIS_THRESHOLD = 0.05
local INVIS_PATTERNS = { "invisib", "undetect" }

local function isVisual(instance)
	if instance:FindFirstAncestorOfClass("Tool") then
		return false
	end
	return instance:IsA("BasePart") or instance:IsA("Decal") or instance:IsA("Texture")
end

local function isFace(instance)
	if not (instance:IsA("Decal") or instance:IsA("Texture")) then
		return false
	end

	local parent = instance.Parent
	return (parent ~= nil and parent:IsA("BasePart") and parent.Name:lower() == "head")
		or instance.Name:lower():find("face", 1, true) ~= nil
end

local function matchesEffect(name)
	local lowered = name:lower()
	for _, pattern in ipairs(INVIS_PATTERNS) do
		if lowered:find(pattern, 1, true) then
			return true
		end
	end
	return false
end

local function attributesHaveEffect(instance)
	for name, value in pairs(instance:GetAttributes()) do
		if matchesEffect(name) and (value == true or (typeof(value) == "number" and value > 0)) then
			return true
		end
	end
	return false
end

local function hasInvisibilityEffect(character)
	if attributesHaveEffect(character) then
		return true
	end

	local humanoid = character:FindFirstChildOfClass("Humanoid")
	if humanoid and attributesHaveEffect(humanoid) then
		return true
	end

	for _, descendant in ipairs(character:GetDescendants()) do
		if matchesEffect(descendant.Name) then
			if descendant:IsA("BoolValue") then
				if descendant.Value then
					return true
				end
			elseif descendant:IsA("NumberValue") or descendant:IsA("IntValue") then
				if descendant.Value > 0 then
					return true
				end
			else
				return true
			end
		end
	end

	return false
end

local function isInvisibleByParts(data)
	local visibleCount, hiddenCount = 0, 0

	for instance, transparency in pairs(data.baseline) do
		if instance.Parent and not data.ignored[instance] and instance:IsA("BasePart") and transparency < 0.95 then
			visibleCount += 1
			if instance.Transparency > transparency + INVIS_THRESHOLD
				or instance.LocalTransparencyModifier > INVIS_THRESHOLD then
				hiddenCount += 1
			end
		end
	end

	return visibleCount > 0 and hiddenCount / visibleCount >= 0.5
end

local function untrackCharacter(character)
	local data = invis.tracked[character]
	if not data then
		return
	end

	for _, connection in ipairs(data.connections) do
		connection:Disconnect()
	end

	invis.tracked[character] = nil
end

local function trackCharacter(character)
	if invis.tracked[character] or character == localPlayer.Character then
		return
	end

	local data = { visuals = {}, baseline = {}, ignored = {}, hasBaseline = false, connections = {} }

	for _, descendant in ipairs(character:GetDescendants()) do
		if isVisual(descendant) then
			data.visuals[descendant] = true
		end
	end

	table.insert(data.connections, character.DescendantAdded:Connect(function(descendant)
		if not isVisual(descendant) then
			return
		end

		if data.hasBaseline and not descendant:IsA("Accessory")
			and descendant:FindFirstAncestorOfClass("Accessory") == nil and not isFace(descendant) then
			data.ignored[descendant] = true
			return
		end

		data.visuals[descendant] = true
	end))
	table.insert(data.connections, character.DescendantRemoving:Connect(function(descendant)
		data.visuals[descendant] = nil
		data.baseline[descendant] = nil
		data.ignored[descendant] = nil
	end))
	table.insert(data.connections, character.AncestryChanged:Connect(function(_, parent)
		if not parent then
			untrackCharacter(character)
		end
	end))

	invis.tracked[character] = data
end

local function hookPlayer(player)
	if player == localPlayer then
		return
	end

	if player.Character then
		trackCharacter(player.Character)
	end

	track(player.CharacterAdded:Connect(trackCharacter))
	track(player.CharacterRemoving:Connect(untrackCharacter))
end

for _, player in ipairs(playersService:GetPlayers()) do
	hookPlayer(player)
end
track(playersService.PlayerAdded:Connect(hookPlayer))

track(runService.RenderStepped:Connect(function()
	if not invis.enabled then
		return
	end

	for character, data in pairs(invis.tracked) do
		if not character.Parent then
			untrackCharacter(character)
			continue
		end

		local invisible = hasInvisibilityEffect(character) or (data.hasBaseline and isInvisibleByParts(data))

		if not invisible then
			for instance in pairs(data.visuals) do
				if instance.Parent and not data.ignored[instance] then
					local current = instance.Transparency
					local previous = data.baseline[instance]

					if previous ~= nil and not isFace(instance) and math.abs(current - previous) > 0.25 then
						data.ignored[instance] = true
						data.baseline[instance] = nil
						data.visuals[instance] = nil
					else
						data.baseline[instance] = current
					end
				end
			end

			data.hasBaseline = true
		elseif data.hasBaseline then
			for instance, transparency in pairs(data.baseline) do
				if instance.Parent and not data.ignored[instance] and transparency < 0.95 then
					if instance.Transparency > transparency then
						instance.Transparency = transparency
					end

					if instance:IsA("BasePart") and instance.LocalTransparencyModifier ~= 0 then
						instance.LocalTransparencyModifier = 0
					end
				end
			end
		end
	end
end))

-- 1x1x1x1 aimbot.
local aim = {
	enabled = false,
	wallCheck = false,
	wallClamp = true,
	lockTarget = true,
	smartPriority = true,
	facingWeight = 0.35,
	smoothness = 1,
	pingFactor = 0.5,
	jukeDamp = 0.45,
	autoConfigure = true,
	abilities = {
		MassInfection = {
			enabled = true, windup = 1.7, speed = 104, lifetime = 6, maxRange = 160,
			extraLead = 0, maxPredict = 2.2, animIds = { ["99050723653468"] = true },
		},
		Entanglement = {
			enabled = true, windup = 0.75, speed = 125, lifetime = 1, maxRange = 125,
			extraLead = 0, maxPredict = 1.4, animIds = { ["133272604443790"] = true },
		},
	},
}

local STAT_SPEED, STAT_MOVE, STAT_DISP, STAT_WINDOW = 1.6, 0.08, 0.18, 0.12
local MAX_TARGET_SPEED, VEL_SMOOTH, PING_SMOOTH, MAX_PING = 120, 16, 10, 0.35

local targetData = setmetatable({}, { __mode = "k" })
local smoothedPing = 0
local activeAbility, activeStart, lockedTarget = nil, 0, nil
local lockedHumanoid, savedAutoRotate, savedShiftLock = nil, nil, false
local lastSkin = nil
local shiftLock = nil

pcall(function()
	setthreadidentity(2)
	shiftLock = require(replicatedStorage.Systems.Player.Game.SmoothShiftLock)
	setthreadidentity(8)
end)

local function getSurvivors()
	local folder = workspaceService:FindFirstChild("Players")
	return folder and folder:FindFirstChild("Survivors")
end

local function is1x4(character)
	if not character or not character.Parent then
		return false
	end
	return (character:GetAttribute("CharacterName") or character.Name) == "1x1x1x1"
end

local function rayParams()
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.IgnoreWater = true
	params.RespectCanCollide = true
	local folder = workspaceService:FindFirstChild("Players")
	params.FilterDescendantsInstances = folder and { folder } or { localPlayer.Character }
	return params
end

local function hasLineOfSight(origin, model, root)
	local direction = root.Position - origin
	if direction.Magnitude < 0.05 then
		return true
	end
	local hit = workspaceService:Raycast(origin, direction, rayParams())
	return not hit or hit.Instance:IsDescendantOf(model)
end

local function clampToWall(startPos, predicted)
	if not aim.wallClamp then
		return predicted
	end

	local direction = predicted - startPos
	if direction.Magnitude < 0.2 then
		return predicted
	end

	local hit = workspaceService:Raycast(startPos, direction, rayParams())
	if hit then
		return startPos + direction.Unit * math.max(0, (hit.Position - startPos).Magnitude - 1.5)
	end
	return predicted
end

local function collectAnimIds(value, out)
	if type(value) == "string" or type(value) == "number" then
		local id = tostring(value):match("%d+")
		if id then
			out[id] = true
		end
	elseif type(value) == "table" then
		for _, inner in pairs(value) do
			collectAnimIds(inner, out)
		end
	end
end

local function applyKillerConfig(cfg)
	if type(cfg) ~= "table" then
		return
	end

	local mass, ent = aim.abilities.MassInfection, aim.abilities.Entanglement
	if type(cfg.MassInfectionShockwaveSpeed) == "number" and cfg.MassInfectionShockwaveSpeed > 0 then
		mass.speed = cfg.MassInfectionShockwaveSpeed
	end
	if type(cfg.MassInfectionShockwaveLifetime) == "number" and cfg.MassInfectionShockwaveLifetime > 0 then
		mass.lifetime = cfg.MassInfectionShockwaveLifetime
	end
	if type(cfg.EntanglementSpeed) == "number" and cfg.EntanglementSpeed > 0 then
		ent.speed = cfg.EntanglementSpeed
	end
	if type(cfg.EntanglementLifetime) == "number" and cfg.EntanglementLifetime > 0 then
		ent.lifetime = cfg.EntanglementLifetime
	end

	if type(cfg.Animations) == "table" then
		if cfg.Animations.MassInfection then
			collectAnimIds(cfg.Animations.MassInfection, mass.animIds)
		end
		if cfg.Animations.Entanglement then
			collectAnimIds(cfg.Animations.Entanglement, ent.animIds)
		end
	end
end

local function autoConfigure(character)
	if not aim.autoConfigure then
		return
	end

	local skin = character:GetAttribute("SkinName") or ""
	if lastSkin == skin then
		return
	end
	lastSkin = skin

	local assets = replicatedStorage:FindFirstChild("Assets")
	if not assets then
		return
	end

	local function load(container)
		local module = container and container:FindFirstChild("Config")
		if not module then
			return
		end

		local ok, cfg
		pcall(setthreadidentity, 2)
		ok, cfg = pcall(require, module)
		pcall(setthreadidentity, 8)
		if ok then
			applyKillerConfig(cfg)
		end
	end

	local killers = assets:FindFirstChild("Killers")
	load(killers and killers:FindFirstChild("1x1x1x1"))

	if skin ~= "" then
		local skins = assets:FindFirstChild("Skins")
		local killerSkins = skins and skins:FindFirstChild("Killers")
		local own = killerSkins and killerSkins:FindFirstChild("1x1x1x1")
		load(own and own:FindFirstChild(skin))
	end
end

local function updateTracking(delta)
	local rawPing = 0
	pcall(function()
		rawPing = math.clamp(localPlayer:GetNetworkPing(), 0, MAX_PING)
	end)
	local pingAlpha = 1 - math.exp(-PING_SMOOTH * math.max(delta, 0.001))
	smoothedPing = smoothedPing == 0 and rawPing or (smoothedPing + (rawPing - smoothedPing) * pingAlpha)

	local survivors = getSurvivors()
	if not survivors then
		return
	end

	local now = os.clock()
	local velAlpha = 1 - math.exp(-VEL_SMOOTH * math.max(delta, 0.001))

	for _, model in ipairs(survivors:GetChildren()) do
		local root = model:FindFirstChild("HumanoidRootPart")
		local humanoid = model:FindFirstChildOfClass("Humanoid")
		if not (root and humanoid and humanoid.Health > 0) then
			continue
		end

		local pos = root.Position
		local entry = targetData[model]
		if not entry or entry.root ~= root then
			targetData[model] = {
				root = root, lastPos = pos, anchorPos = pos, anchorTime = now,
				velocity = Vector3.zero, lastDir = Vector3.zero, juke = 0, stationary = true,
			}
			continue
		end

		local raw = delta > 0 and ((pos - entry.lastPos) / delta) or Vector3.zero
		raw = Vector3.new(raw.X, 0, raw.Z)

		if delta > 0.25 or raw.Magnitude > MAX_TARGET_SPEED then
			entry.velocity = Vector3.zero
		else
			entry.velocity = entry.velocity:Lerp(raw, velAlpha)
		end

		local speed = entry.velocity.Magnitude
		if speed > 1 then
			local direction = entry.velocity.Unit
			if entry.lastDir.Magnitude > 0.5 then
				local turn = math.clamp(1 - entry.lastDir:Dot(direction), 0, 2) * 0.5
				entry.juke = entry.juke + (turn - entry.juke) * velAlpha
			end
			entry.lastDir = direction
		else
			entry.juke = entry.juke * (1 - velAlpha)
		end

		if now - entry.anchorTime >= STAT_WINDOW then
			local disp = Vector3.new(pos.X - entry.anchorPos.X, 0, pos.Z - entry.anchorPos.Z).Magnitude
			entry.stationary = speed < STAT_SPEED and humanoid.MoveDirection.Magnitude < STAT_MOVE and disp < STAT_DISP
			entry.anchorPos, entry.anchorTime = pos, now
		elseif humanoid.MoveDirection.Magnitude < STAT_MOVE and speed < STAT_SPEED * 0.6 then
			entry.stationary = true
		elseif speed > STAT_SPEED * 1.5 then
			entry.stationary = false
		end

		entry.lastPos = pos
	end
end

local function solveIntercept(relPos, velocity, projSpeed)
	if projSpeed <= 0 then
		return 0
	end

	local a = velocity:Dot(velocity) - projSpeed * projSpeed
	local b = 2 * relPos:Dot(velocity)
	local c = relPos:Dot(relPos)
	if c < 0.0001 then
		return 0
	end

	if math.abs(a) < 0.0001 then
		if math.abs(b) > 0.0001 and -c / b >= 0 then
			return -c / b
		end
		return relPos.Magnitude / projSpeed
	end

	local disc = b * b - 4 * a * c
	if disc < 0 then
		return relPos.Magnitude / projSpeed
	end

	local root = math.sqrt(disc)
	local best = math.huge
	for _, t in ipairs({ (-b - root) / (2 * a), (-b + root) / (2 * a) }) do
		if t >= 0 and t < best then
			best = t
		end
	end
	return best < math.huge and best or relPos.Magnitude / projSpeed
end

local function validTarget(model, myPos, maxRange)
	if not model or not model.Parent or model == localPlayer.Character then
		return nil
	end

	local root = model:FindFirstChild("HumanoidRootPart")
	local humanoid = model:FindFirstChildOfClass("Humanoid")
	if not (root and humanoid) or humanoid.Health <= 0 then
		return nil
	end
	if (root.Position - myPos).Magnitude > maxRange then
		return nil
	end
	if aim.wallCheck and not hasLineOfSight(myPos, model, root) then
		return nil
	end
	return root
end

local function selectTarget(myRoot, maxRange)
	local survivors = getSurvivors()
	if not survivors then
		return nil, nil
	end

	local myPos = myRoot.Position
	local look = Vector3.new(myRoot.CFrame.LookVector.X, 0, myRoot.CFrame.LookVector.Z)
	look = look.Magnitude > 0.001 and look.Unit or Vector3.new(0, 0, -1)

	local bestModel, bestRoot, bestScore = nil, nil, math.huge
	for _, model in ipairs(survivors:GetChildren()) do
		local root = validTarget(model, myPos, maxRange)
		if root then
			local delta = Vector3.new(root.Position.X - myPos.X, 0, root.Position.Z - myPos.Z)
			local score = delta.Magnitude
			if aim.smartPriority and score > 0.1 then
				local penalty = (1 - math.clamp(look:Dot(delta.Unit), -1, 1)) * 0.5
				score = score * (1 + penalty * aim.facingWeight)
			end
			if score < bestScore then
				bestScore, bestModel, bestRoot = score, model, root
			end
		end
	end

	return bestModel, bestRoot
end

local function remainingWindup(character, cfg)
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
	if animator then
		for _, animTrack in ipairs(animator:GetPlayingAnimationTracks()) do
			if animTrack.IsPlaying and animTrack.Animation then
				local id = tostring(animTrack.Animation.AnimationId):match("%d+")
				if id and cfg.animIds[id] then
					local speed = math.abs(animTrack.Speed)
					if speed < 0.001 then
						speed = 1
					end
					return math.max(0, cfg.windup - animTrack.TimePosition / speed)
				end
			end
		end
	end
	return math.max(0, cfg.windup - (os.clock() - activeStart))
end

local function predictPosition(myPos, model, root, windupLeft, cfg)
	local entry = targetData[model]
	if entry and entry.stationary then
		return root.Position
	end

	local velocity = entry and entry.velocity
		or Vector3.new(root.AssemblyLinearVelocity.X, 0, root.AssemblyLinearVelocity.Z)
	if velocity.Magnitude < STAT_SPEED or velocity.Magnitude > MAX_TARGET_SPEED then
		return root.Position
	end

	local dist = (root.Position - myPos).Magnitude
	local distScale = 1
	if dist > 55 then
		distScale = 1 - math.clamp((dist - 55) / 85, 0, 1) * 0.28
	end

	local jukeScale = 1 - math.clamp((entry and entry.juke or 0) * aim.jukeDamp, 0, 0.45)
	local effective = velocity * (distScale * jukeScale)

	local preDelay = windupLeft + smoothedPing * aim.pingFactor + cfg.extraLead
	local future = root.Position + effective * preDelay
	local relPos = Vector3.new(future.X - myPos.X, 0, future.Z - myPos.Z)
	local flight = solveIntercept(relPos, effective, cfg.speed)
	local lead = math.clamp(preDelay + flight, 0, cfg.maxPredict)

	return clampToWall(root.Position, root.Position + effective * lead)
end

local function restoreControl()
	if lockedHumanoid and lockedHumanoid.Parent and savedAutoRotate ~= nil then
		lockedHumanoid.AutoRotate = savedAutoRotate
	end
	lockedHumanoid, savedAutoRotate = nil, nil

	if savedShiftLock and shiftLock and not shiftLock.Enabled then
		pcall(function()
			shiftLock:ToggleShiftLock()
		end)
	end
	savedShiftLock = false
end

local function resetActive()
	activeAbility, lockedTarget = nil, nil
	restoreControl()
end

local function detectAbility(character)
	local multipliers = character:FindFirstChild("SpeedMultipliers")
	if not multipliers then
		return nil
	end

	for _, name in ipairs({ "MassInfection", "Entanglement" }) do
		if aim.abilities[name].enabled and multipliers:FindFirstChild(name) then
			return name
		end
	end
	return nil
end

track(runService.Heartbeat:Connect(function(delta)
	if aim.enabled then
		updateTracking(delta)
	end
end))

runService:BindToRenderStep(RENDER_NAME, Enum.RenderPriority.Camera.Value + 2, function(delta)
	if not alive then
		return
	end

	local character = localPlayer.Character
	if not aim.enabled or not is1x4(character) then
		if activeAbility then
			resetActive()
		end
		return
	end

	autoConfigure(character)

	local root = character:FindFirstChild("HumanoidRootPart")
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	if not root or not humanoid or humanoid.Health <= 0 or root.Anchored then
		if activeAbility then
			resetActive()
		end
		return
	end

	local current = detectAbility(character)
	if not current then
		if activeAbility then
			resetActive()
		end
		return
	end

	local cfg = aim.abilities[current]
	if current ~= activeAbility then
		activeAbility, activeStart, lockedTarget = current, os.clock(), nil
	end

	local windupLeft = remainingWindup(character, cfg)
	if windupLeft <= 0 then
		restoreControl()
		return
	end

	local model, targetRoot
	if aim.lockTarget and lockedTarget then
		targetRoot = validTarget(lockedTarget, root.Position, cfg.maxRange)
		if targetRoot then
			model = lockedTarget
		else
			lockedTarget = nil
		end
	end

	if not model then
		model, targetRoot = selectTarget(root, cfg.maxRange)
		if aim.lockTarget then
			lockedTarget = model
		end
	end

	if not model or not targetRoot then
		restoreControl()
		return
	end

	local point = predictPosition(root.Position, model, targetRoot, windupLeft, cfg)
	local flat = Vector3.new(point.X, root.Position.Y, point.Z)
	if (flat - root.Position).Magnitude < 0.05 then
		return
	end

	if lockedHumanoid ~= humanoid then
		restoreControl()
		lockedHumanoid, savedAutoRotate = humanoid, humanoid.AutoRotate
		humanoid.AutoRotate = false
		if shiftLock and shiftLock.Enabled then
			savedShiftLock = true
			pcall(function()
				shiftLock:ToggleShiftLock()
			end)
		end
	end

	local goal = CFrame.lookAt(root.Position, flat)
	if aim.smoothness >= 1 then
		root.CFrame = goal
	else
		local alpha = 1 - (1 - math.clamp(aim.smoothness, 0.01, 1)) ^ (math.max(delta, 0.001) * 60)
		root.CFrame = CFrame.new(root.Position) * root.CFrame.Rotation:Lerp(goal.Rotation, alpha)
	end
end)

-- UI.
local aimBox, box
do
	local generalBox = Host.Tabs.General:AddRightGroupbox("Intelligent Render", "monitor")
	generalBox:AddToggle("ex_intelRender", {
		Text = "Intelligent Render",
		Tooltip = "Stops rendering the lobby during rounds.",
		Default = false,
		Callback = function(value)
			lobbyState.enabled = value
			syncLobby()
		end,
	})

	local antiBox = Host.Tabs.Anti:AddLeftGroupbox("Anti Invisible", "eye")
	antiBox:AddToggle("ex_antiInvisible", {
		Text = "Anti Invisible",
		Tooltip = "Shows players that turn invisible.",
		Default = false,
		Callback = function(value)
			invis.enabled = value
		end,
	})

	aimBox = Host.Tabs.Killer:AddLeftTabbox("1x1x1x1")
	box = aimBox:AddTab("Aimbot")
	local mass = aim.abilities.MassInfection
	local ent = aim.abilities.Entanglement

	box:AddToggle("ex_aimEnabled", {
		Text = "Ability Aimbot",
		Default = false,
		Callback = function(value)
			aim.enabled = value
			if not value then
				resetActive()
			end
		end,
	})
	box:AddToggle("ex_aimMass", {
		Text = "Mass Infection Aim",
		Default = false,
		Callback = function(value)
			mass.enabled = value
		end,
	})
	box:AddToggle("ex_aimEnt", {
		Text = "Entanglement Aim",
		Default = false,
		Callback = function(value)
			ent.enabled = value
		end,
	})
	box:AddToggle("ex_aimWall", {
		Text = "Wall Check",
		Default = false,
		Callback = function(value)
			aim.wallCheck = value
		end,
	})
	box:AddToggle("ex_aimClamp", {
		Text = "Clamp Prediction to Walls",
		Default = false,
		Callback = function(value)
			aim.wallClamp = value
		end,
	})
	box:AddToggle("ex_aimLock", {
		Text = "Lock Target During Windup",
		Default = false,
		Callback = function(value)
			aim.lockTarget = value
		end,
	})
	box:AddToggle("ex_aimSmart", {
		Text = "Smart Target Priority",
		Tooltip = "Off picks the closest survivor.",
		Default = false,
		Callback = function(value)
			aim.smartPriority = value
		end,
	})
	box:AddToggle("ex_aimAuto", {
		Text = "Auto Configure (skin)",
		Default = false,
		Callback = function(value)
			aim.autoConfigure = value
			lastSkin = nil
		end,
	})
	box:AddSlider("ex_aimFacing", {
		Text = "Facing Weight",
		Min = 0, Max = 1, Default = 0.35, Rounding = 2,
		Callback = function(value)
			aim.facingWeight = value
		end,
	})
	box:AddSlider("ex_aimSmooth", {
		Text = "Aim Smoothness",
		Min = 0.05, Max = 1, Default = 1, Rounding = 2,
		Callback = function(value)
			aim.smoothness = value
		end,
	})
	box:AddSlider("ex_aimPing", {
		Text = "Ping Compensation",
		Min = 0, Max = 1.5, Default = 0.5, Rounding = 2,
		Callback = function(value)
			aim.pingFactor = value
		end,
	})
	box:AddSlider("ex_aimJuke", {
		Text = "Juke Dampening",
		Min = 0, Max = 1, Default = 0.45, Rounding = 2,
		Callback = function(value)
			aim.jukeDamp = value
		end,
	})

	box:AddDivider()
	box:AddSlider("ex_massLead", {
		Text = "Mass Infection Prediction",
		Min = -0.5, Max = 1, Default = 0, Rounding = 2, Suffix = " s",
		Callback = function(value)
			mass.extraLead = value
		end,
	})
	box:AddSlider("ex_massMaxPred", {
		Text = "Mass Infection Max Predict",
		Min = 0.5, Max = 4, Default = 2.2, Rounding = 1, Suffix = " s",
		Callback = function(value)
			mass.maxPredict = value
		end,
	})
	box:AddSlider("ex_massRange", {
		Text = "Mass Infection Range",
		Min = 40, Max = 220, Default = 160, Rounding = 0, Suffix = " st",
		Callback = function(value)
			mass.maxRange = value
		end,
	})

	box:AddDivider()
	box:AddSlider("ex_entLead", {
		Text = "Entanglement Prediction",
		Min = -0.5, Max = 1, Default = 0, Rounding = 2, Suffix = " s",
		Callback = function(value)
			ent.extraLead = value
		end,
	})
	box:AddSlider("ex_entMaxPred", {
		Text = "Entanglement Max Predict",
		Min = 0.5, Max = 3, Default = 1.4, Rounding = 1, Suffix = " s",
		Callback = function(value)
			ent.maxPredict = value
		end,
	})
	box:AddSlider("ex_entRange", {
		Text = "Entanglement Range",
		Min = 30, Max = 180, Default = 125, Rounding = 0, Suffix = " st",
		Callback = function(value)
			ent.maxRange = value
		end,
	})
end

if Host.killPanels then
	Host.killPanels["1x1x1x1"] = { tabbox = aimBox, first = box }
	if Host.killRefresh then
		Host.killRefresh()
	end
end

table.insert(Host.cleanup, function()
	alive = false
	aim.enabled = false
	invis.enabled = false
	lobbyState.enabled = false

	pcall(function()
		runService:UnbindFromRenderStep(RENDER_NAME)
	end)

	restoreLobby()
	resetActive()

	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end

	for character in pairs(invis.tracked) do
		untrackCharacter(character)
	end
end)

end

-- Module: nesp.
local function nespModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")

-- State.
local localPlayer = playersService.LocalPlayer
local csAlive = true
local visFolder, a742pFolder = nil, nil

local espOpacityPct = 100
	local function espT(t)
		return math.clamp(1 - (1 - t) * (espOpacityPct / 100), 0, 1)
	end
	rawset(_G, "__CS_ESP_T", espT)
local forsakenFK = {}
	do
		local guiRoot = nil
		local function ensureGui()
			if guiRoot and guiRoot.Parent then return guiRoot end
			local ok, hui = pcall(function() return (gethui and gethui()) or game:GetService("CoreGui") end)
			local g = Instance.new("ScreenGui")
			g.Name = "CSFK_TextTags"
			g.ResetOnSpawn = false
			g.IgnoreGuiInset = true
			pcall(function() g.DisplayOrder = 100 end)
			g.Parent = (ok and hui) or game:GetService("CoreGui")
			g:SetAttribute("GEN", 4)
			guiRoot = g
			return g
		end
		forsakenFK.textTag = function()
			local g = ensureGui()
			local tl = Instance.new("TextLabel")
			tl.BackgroundTransparency = 1
			tl.AutomaticSize = Enum.AutomaticSize.XY
			tl.Size = UDim2.new(0, 0, 0, 0)
			tl.Font = Enum.Font.GothamBold
			pcall(function() tl.FontFace = Font.new("rbxasset://fonts/families/GothamSSm.json", Enum.FontWeight.Bold) end)
			tl.TextSize = 14
			tl.TextColor3 = Color3.new(1, 1, 1)
			tl.TextStrokeTransparency = 0.15
			tl.TextStrokeColor3 = Color3.new(0, 0, 0)
			tl.TextWrapped = false
			tl.RichText = true
			tl.Text = ""
			tl.Visible = false
			tl.Parent = g
			local centered = true
			local customAnchor = nil
			local pos = Vector2.new(0, 0)
			local function place()
				tl.AnchorPoint = customAnchor or (centered and Vector2.new(0.5, 0.5) or Vector2.zero)
				tl.Position = UDim2.fromOffset(pos.X, pos.Y)
			end
			place()
			local bag = {}
			local vis = false
			local txtVal = ""
			local colVal = Color3.new(1, 1, 1)
			local szVal = 14
			local function removeFn()
				pcall(function() tl:Destroy() end)
			end
			return setmetatable({}, {
				__index = function(_, k)
					if k == "Visible" then
						return vis
					elseif k == "Text" then
						return txtVal
					elseif k == "Color" then
						return colVal
					elseif k == "Size" or k == "TextSize" then
						return szVal
					elseif k == "Position" then
						return pos
					elseif k == "AbsoluteSize" then
						return tl.AbsoluteSize
					elseif k == "Remove" or k == "Destroy" then
						return removeFn
					elseif k == "Anchor" then
						return tl.AnchorPoint
					end
					local b = bag[k]
					if b ~= nil then return b end
					local ok, val = pcall(function() return tl[k] end)
					if ok then return val end
					return nil
				end,
				__newindex = function(_, k, v)
					if k == "Position" then
						if pos.X ~= v.X or pos.Y ~= v.Y then
							pos = v
							tl.Position = UDim2.fromOffset(v.X, v.Y)
						end
					elseif k == "Visible" then
						local want = (v == true)
						if vis ~= want then
							vis = want
							tl.Visible = want
						end
					elseif k == "Text" then
						local s = tostring(v or "")
						if txtVal ~= s then
							txtVal = s
							tl.Text = s
						end
					elseif k == "Color" then
						if colVal ~= v then
							colVal = v
							tl.TextColor3 = v
						end
					elseif k == "Size" or k == "TextSize" then
						if type(v) == "number" then
							if szVal ~= v then
								szVal = v
								tl.TextSize = v
							end
						else
							tl.Size = v
						end
					elseif k == "Anchor" then
						customAnchor = (typeof(v) == "Vector2") and v or nil
						place()
					elseif k == "Center" then
						centered = v
						place()
					elseif k == "Outline" then
						tl.TextStrokeTransparency = (v == true and 0.15) or (v == false and 1) or (type(v) == "number" and v) or 0.15
					elseif k == "OutlineColor" then
						tl.TextStrokeColor3 = v
					elseif k == "Font" or k == "FontFace" or k == "TextScaled" or k == "ZIndex" or k == "Name" or k == "RichText" then
						pcall(function() tl[k] = v end)
					else
						bag[k] = v
					end
				end,
			})
		end
	end
do
	local OBJ = {
		master = false, itemsOn = false, tagsOn = false, azureRadius = false,
		perType = { Graffiti = true, TaphTrap = true, Ritual = true, Builderman = true, AzureTrap = true },
		colors = {
			Graffiti = Color3.fromRGB(255, 192, 203),
			TaphTrap = Color3.fromRGB(255, 165, 0),
			Ritual = Color3.fromRGB(170, 120, 255),
			Builderman = Color3.fromRGB(90, 200, 250),
			AzureTrap = Color3.fromRGB(255, 30, 30),
			Items = Color3.fromRGB(89, 0, 255),
		},
	}
	rawset(_G, "CS_OBJ", OBJ)

	local REG = {
		{ key = "Graffiti", label = "Graffiti", trans = true,
			match = function(d) return d.Name == "GraffitiCL" end },
		{ key = "TaphTrap", label = "Taph Trap", trans = false,
			match = function(d) return d.Name == "SubspaceTripmine" or d:FindFirstChild("Wire") ~= nil end },
		{ key = "Ritual", label = "Ritual", trans = true,
			match = function(d) return string.find(d.Name, "RespawnLocation", 1, true) ~= nil end },
		{ key = "Builderman", label = "Sentry/Dispenser", trans = false,
			match = function(d) return d.Name == "BuildermanSentry" or d.Name == "BuildermanDispenser" end },
		{ key = "AzureTrap", label = "Azure Trap", trans = false,
			match = function(d)
				if not (d:IsA("Model") and d.Parent and d.Parent.Name == "Ingame") then
					return false
				end
				local name = d.Name
				if name == "GroundBulbModel" or name == "GroundBulb" then
					return d.PrimaryPart ~= nil or d:FindFirstChildWhichIsA("BasePart") ~= nil
				end
				if name == "VineModel" then
					return d:FindFirstChild("AnimationController") ~= nil or d:FindFirstChild("RootPart") ~= nil
				end
				return false
			end,
			radius = function(d)
				local name = d.Name
				if name == "GroundBulbModel" or name == "GroundBulb" then return 30 end
				if name == "VineModel" then return 20 end
				return nil
			end },
	}
	local ITEM_MATCH = { BloxyCola = true, Medkit = true }
	local HLNAME = "NP_ObjHL"

	local reg, items = {}, {}
	local conns, ingame = {}, nil
	local scannedMasterFor, scannedItemsFor = nil, nil
	local supConn, tagConn = nil, nil
	local players = game:GetService("Players")
	local rs = game:GetService("RunService")

	local function baseOf(d)
		if not d then return nil end
		if d:IsA("Model") then return d.PrimaryPart or d:FindFirstChildWhichIsA("BasePart", true) end
		if d:IsA("Tool") then
			return d:FindFirstChild("ItemRoot", true) or d:FindFirstChild("Handle", true) or d:FindFirstChildWhichIsA("BasePart", true)
		end
		if d:IsA("BasePart") then return d end
		return nil
	end
	OBJ.baseOf = baseOf

	local function findEntry(d)
		if not (d:IsA("Model") or d:IsA("BasePart")) then return nil end
		local nm = d.Name
		if nm == "GraffitiCL" then return REG[1] end
		if nm == "SubspaceTripmine" or (d:IsA("Model") and d:FindFirstChild("Wire") ~= nil) then return REG[2] end
		if string.find(nm, "RespawnLocation", 1, true) ~= nil then return REG[3] end
		if nm == "BuildermanSentry" or nm == "BuildermanDispenser" then return REG[4] end
		if (nm == "GroundBulbModel" or nm == "GroundBulb" or nm == "VineModel") and d:IsA("Model") and d.Parent and d.Parent.Name == "Ingame" then
			local ok, res = pcall(REG[5].match, d)
			if ok and res then return REG[5] end
		end
		return nil
	end

	local function applyHL(target, color)
		local adornee = target
		if target:IsA("Tool") then
			adornee = baseOf(target) or target
		end
		local fT, oT = espT(0.65), espT(0.3)
		local hl = target:FindFirstChild(HLNAME)
		if not hl then
			hl = Instance.new("Highlight")
			hl.Name = HLNAME
			hl.FillTransparency = fT
			hl.OutlineTransparency = oT
			hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
			hl.Parent = target
		else
			if math.abs(hl.FillTransparency - fT) > 0.01 then hl.FillTransparency = fT end
			if math.abs(hl.OutlineTransparency - oT) > 0.01 then hl.OutlineTransparency = oT end
		end
		if hl.Adornee ~= adornee then hl.Adornee = adornee end
		if hl.FillColor ~= color then hl.FillColor = color end
		if hl.OutlineColor ~= color then hl.OutlineColor = color end
		return hl
	end

	local function rmReg(inst)
		local rec = reg[inst]
		if not rec then return end
		if rec.hl then pcall(function() rec.hl:Destroy() end) end
		if rec.tag then pcall(function() rec.tag.Remove() end) end
		if rec.cyl then pcall(function() rec.cyl:Destroy() end) end
		if rec.trans and rec.savedT ~= nil and inst.Parent then
			pcall(function() inst.Transparency = rec.savedT end)
		end
		reg[inst] = nil
	end

	local function rmItem(tool)
		local rec = items[tool]
		if not rec then return end
		if rec.hl then pcall(function() rec.hl:Destroy() end) end
		if rec.box then pcall(function() rec.box:Destroy() end) end
		if rec.tag then pcall(function() rec.tag.Remove() end) end
		items[tool] = nil
	end

	local function clearRegAll()
		for inst in pairs(reg) do rmReg(inst) end
	end

	local function clearItemsAll()
		for tool in pairs(items) do rmItem(tool) end
	end

	local function syncObjTag(rec, label, color)
		if OBJ.tagsOn then
			if not rec.tag then
				rec.tag = forsakenFK.textTag()
				rec._vis, rec._lx, rec._ly = nil, nil, nil
			end
			rec.tag.Text = label
			rec.tag.Color = color
			rec.tag.Size = 14
		elseif rec.tag then
			rec.tag.Remove()
			rec.tag = nil
			rec._vis, rec._lx, rec._ly = nil, nil, nil
		end
	end

	local function applyReg(inst, entry)
		local active = OBJ.master and OBJ.perType[entry.key]
		local rec = reg[inst]
		if not active then
			if rec then rmReg(inst) end
			return
		end
		local bp = baseOf(inst)
		if not bp then
			if rec then rmReg(inst) end
			return
		end
		if not rec then
			rec = { entry = entry, bp = bp }
			reg[inst] = rec
			if entry.trans and inst:IsA("BasePart") then
				rec.trans = true
				rec.savedT = inst.Transparency
				pcall(function() inst.Transparency = 0 end)
			end
		else
			rec.bp = bp
		end
		local col = OBJ.colors[entry.key]
		rec.hl = applyHL(inst, col)
		syncObjTag(rec, entry.label, col)
		if rec.cyl and rec.cyl.Parent ~= inst then
			rec.cyl = nil
		end
		if OBJ.azureRadius and entry.radius then
			local okR, r = pcall(entry.radius, inst)
			if okR and r and bp then
				local cyl = inst:FindFirstChild("NP_ObjRadius")
				if not cyl then
					cyl = Instance.new("CylinderHandleAdornment")
					cyl.Name = "NP_ObjRadius"
					cyl.Color3 = Color3.fromRGB(255, 30, 30)
					cyl.Transparency = 0.75
					cyl.Height = 0.05
					cyl.AlwaysOnTop = true
					cyl.Parent = inst
				end
				cyl.Adornee = bp
				cyl.Radius = r
				cyl.CFrame = bp.CFrame:ToObjectSpace(CFrame.new(bp.Position) * CFrame.Angles(1.5707963267948966, 0, 0))
				rec.cyl = cyl
			elseif rec.cyl then
				pcall(function() rec.cyl:Destroy() end)
				rec.cyl = nil
			end
		elseif rec.cyl then
			pcall(function() rec.cyl:Destroy() end)
			rec.cyl = nil
		end
	end

	local function applyItem(tool)
		local active = OBJ.itemsOn and ITEM_MATCH[tool.Name] == true
		local rec = items[tool]
		if not active then
			if rec then rmItem(tool) end
			return
		end
		local bp = baseOf(tool)
		if not bp then
			if rec then rmItem(tool) end
			return
		end
		if not rec then
			rec = {}
			items[tool] = rec
		end
		local col = OBJ.colors.Items
		rec.bp = bp
		rec.hl = applyHL(tool, col)
		local box = tool:FindFirstChild("NP_ItemBox")
		if not box then
			box = Instance.new("BoxHandleAdornment")
			box.Name = "NP_ItemBox"
			box.AlwaysOnTop = true
			box.ZIndex = 7
			box.Transparency = 0.45
			box.Parent = tool
		end
		box.Adornee = bp
		box.Size = bp.Size + Vector3.new(0.25, 0.25, 0.25)
		box.Color3 = col
		rec.box = box
		syncObjTag(rec, tool.Name, col)
	end

	local pendingTargets = setmetatable({}, { __mode = "k" })

	local function detachConns()
		if conns.added then pcall(function() conns.added:Disconnect() end) conns.added = nil end
		if conns.rem then pcall(function() conns.rem:Disconnect() end) conns.rem = nil end
		table.clear(pendingTargets)
	end

	local function scanIngame(doMaster, doItems)
		if not ingame then return end
		local scanM = (doMaster ~= false) and OBJ.master
		local scanI = (doItems ~= false) and OBJ.itemsOn
		if not (scanM or scanI) then return end
		for _, d in ipairs(ingame:GetDescendants()) do
			if (d:IsA("Tool") or d:IsA("Model")) and ITEM_MATCH[d.Name] == true then
				if scanI then applyItem(d) end
			elseif scanM then
				local e = findEntry(d)
				if e then applyReg(d, e) end
			end
		end
	end

	local RELEVANT_NAMES = {
		BloxyCola = true, Medkit = true, GraffitiCL = true, SubspaceTripmine = true,
		BuildermanSentry = true, BuildermanDispenser = true, GroundBulbModel = true,
		GroundBulb = true, VineModel = true, Wire = true, ItemRoot = true, Handle = true, RootPart = true,
	}
	local CHILD_INDICATOR_NAMES = {
		Wire = true, ItemRoot = true, Handle = true, RootPart = true,
	}

	local function findRelevantAncestor(inst)
		local cur = inst
		local depth = 0
		while cur and cur ~= ingame and depth < 4 do
			local nm = cur.Name
			if RELEVANT_NAMES[nm] or string.find(nm, "RespawnLocation", 1, true) ~= nil then
				if CHILD_INDICATOR_NAMES[nm] then
					return cur:FindFirstAncestorOfClass("Tool") or cur:FindFirstAncestorOfClass("Model") or cur.Parent
				end
				return cur
			end
			cur = cur.Parent
			depth += 1
		end
		return nil
	end

	local cullFar
	local function ensureConns()
		local mp = workspace:FindFirstChild("Map")
		local ing = mp and mp:FindFirstChild("Ingame")
		if ing ~= ingame then
			clearRegAll()
			clearItemsAll()
			ingame = ing
			scannedMasterFor = nil
			scannedItemsFor = nil
			detachConns()
			if not ingame then return end
			conns.added = ingame.DescendantAdded:Connect(function(d)
				if not (OBJ.master or OBJ.itemsOn) then return end
				if not (d:IsA("Model") or d:IsA("Tool") or d:IsA("BasePart") or d:IsA("AnimationController")) then return end
				local target = findRelevantAncestor(d)
				if not target or pendingTargets[target] then return end
				pendingTargets[target] = true
				task.defer(function()
					pendingTargets[target] = nil
					if not target.Parent then return end
					if (target:IsA("Tool") or target:IsA("Model")) and ITEM_MATCH[target.Name] == true then
						applyItem(target)
						if cullFar then pcall(cullFar) end
						return
					end
					if (d:IsA("Tool") or d:IsA("Model")) and ITEM_MATCH[d.Name] == true then
						applyItem(d)
						if cullFar then pcall(cullFar) end
						return
					end
					local e = findEntry(target)
					if e then
						applyReg(target, e)
						if cullFar then pcall(cullFar) end
					else
						local ed = (d ~= target and d.Parent) and findEntry(d) or nil
						if ed then
							applyReg(d, ed)
							if cullFar then pcall(cullFar) end
						end
					end
				end)
			end)
			conns.rem = ingame.DescendantRemoving:Connect(function(d)
				pendingTargets[d] = nil
				if reg[d] then rmReg(d) end
				if items[d] then rmItem(d) end
			end)
		end
		if not ingame then return end
		local needM = OBJ.master and (scannedMasterFor ~= ingame)
		local needI = OBJ.itemsOn and (scannedItemsFor ~= ingame)
		if needM or needI then
			if needM then scannedMasterFor = ingame end
			if needI then scannedItemsFor = ingame end
			scanIngame(needM, needI)
			if cullFar then pcall(cullFar) end
		end
	end

	local function projectSingleTag(inst, rec, cam, myPos, maxDist)
		local t = rec.tag
		if not t then return end
		if rec._inRange == false then
			if rec._vis ~= false then
				rec._vis = false
				t.Visible = false
			end
			return
		end
		local bp = rec.bp
		if bp == nil or bp.Parent == nil then
			bp = baseOf(inst)
			rec.bp = bp
		end
		local show = false
		if bp and bp.Parent then
			local bpPos = bp.Position
			if not myPos or (bpPos - myPos).Magnitude <= maxDist then
				local sp, onScr = cam:WorldToViewportPoint(bpPos)
				if onScr and sp.Z > 0 then
					show = true
					local sx, sy = math.floor(sp.X + 0.5), math.floor(sp.Y + 0.5)
					if sx ~= rec._lx or sy ~= rec._ly then
						rec._lx, rec._ly = sx, sy
						t.Position = Vector2.new(sx, sy)
					end
				end
			end
		end
		if rec._vis ~= show then
			rec._vis = show
			t.Visible = show
		end
	end

	local cachedObjChar, cachedObjHrp = nil, nil
	local function projStep()
		if next(reg) == nil and next(items) == nil then return end
		local cam = workspace.CurrentCamera
		if not cam then return end
		local lp = players.LocalPlayer
		local ch = lp and lp.Character
		if ch ~= cachedObjChar or not (cachedObjHrp and cachedObjHrp.Parent == ch) then
			cachedObjChar = ch
			cachedObjHrp = ch and ch:FindFirstChild("HumanoidRootPart") or nil
		end
		local myPos = cachedObjHrp and cachedObjHrp.Position
		for inst, rec in pairs(reg) do
			projectSingleTag(inst, rec, cam, myPos, 120)
		end
		for tool, rec in pairs(items) do
			projectSingleTag(tool, rec, cam, myPos, 300)
		end
	end

	local function hideTagTable(tblRef)
		for _, rec in pairs(tblRef) do
			rec._vis = false
			if rec.tag then rec.tag.Visible = false end
		end
	end

	local function setTagLoop(on)
		if on and not tagConn then
			tagConn = rs.RenderStepped:Connect(projStep)
		elseif not on and tagConn then
			tagConn:Disconnect()
			tagConn = nil
			hideTagTable(reg)
			hideTagTable(items)
		end
	end

	local MAX_OBJ_HL, MAX_ITEM_HL = 8, 5
	local function cmpDist(a, b) return a.d < b.d end
	local myList, iList = {}, {}
	cullFar = function()
		local lp = players.LocalPlayer
		local ch = lp and lp.Character
		local myHRP = ch and ch:FindFirstChild("HumanoidRootPart")
		local cam = workspace.CurrentCamera
		local myPos = (myHRP and myHRP.Position) or (cam and cam.CFrame.Position)
		if not myPos then return end
		table.clear(myList)
		for inst, rec in pairs(reg) do
			if not inst.Parent or not inst:IsDescendantOf(workspace) or (ingame and not inst:IsDescendantOf(ingame)) then
				rmReg(inst)
			elseif OBJ.master and rec.entry then
				local bp = rec.bp
				if bp == nil or bp.Parent == nil then
					bp = baseOf(inst)
					rec.bp = bp
				end
				if bp and bp.Parent and bp:IsDescendantOf(workspace) then
					local d = (bp.Position - myPos).Magnitude
					if d > 120 then
						rec._inRange = false
						if rec.hl and rec.hl.Parent and rec.hl.Enabled then rec.hl.Enabled = false end
					else
						rec._inRange = true
						myList[#myList + 1] = { d = d, inst = inst, rec = rec }
					end
				else
					rmReg(inst)
				end
			end
		end
		if #myList > MAX_OBJ_HL then
			table.sort(myList, cmpDist)
		end
		for i, e in ipairs(myList) do
			if i <= MAX_OBJ_HL then
				if not e.rec.hl or not e.rec.hl.Parent then
					e.rec.hl = applyHL(e.inst, OBJ.colors[e.rec.entry.key])
				end
				if not e.rec.hl.Enabled then e.rec.hl.Enabled = true end
				if OBJ.azureRadius and e.rec.cyl and (e.rec.entry.key == "AzureTrap") then
					local dynR = e.rec.entry.radius and e.rec.entry.radius(e.inst)
					if dynR and dynR ~= e.rec.cyl.Radius then
						pcall(function() e.rec.cyl.Radius = dynR end)
					end
				end
			else
				if e.rec.hl and e.rec.hl.Parent and e.rec.hl.Enabled then e.rec.hl.Enabled = false end
			end
		end
		table.clear(iList)
		for tool, rec in pairs(items) do
			if not tool.Parent or not tool:IsDescendantOf(workspace) or (ingame and not tool:IsDescendantOf(ingame)) then
				rmItem(tool)
			elseif OBJ.itemsOn then
				local bp = rec.bp
				if bp == nil or bp.Parent == nil then
					bp = baseOf(tool)
					rec.bp = bp
				end
				if bp and bp.Parent then
					local d = (bp.Position - myPos).Magnitude
					if d > 300 then
						rec._inRange = false
						if rec.hl and rec.hl.Parent and rec.hl.Enabled then rec.hl.Enabled = false end
						if rec.box and rec.box.Visible then rec.box.Visible = false end
					else
						rec._inRange = true
						iList[#iList + 1] = { d = d, inst = tool, rec = rec, bp = bp }
					end
				else
					rmItem(tool)
				end
			end
		end
		if #iList > MAX_ITEM_HL then
			table.sort(iList, cmpDist)
		end
		for i, e in ipairs(iList) do
			if i <= MAX_ITEM_HL then
				if not e.rec.hl or not e.rec.hl.Parent then
					e.rec.hl = applyHL(e.inst, OBJ.colors.Items)
				elseif e.rec.hl.Adornee ~= e.bp and e.inst:IsA("Tool") then
					e.rec.hl.Adornee = e.bp
				end
				if not e.rec.hl.Enabled then e.rec.hl.Enabled = true end
				if e.rec.box then
					e.rec.box.Adornee = e.bp
					e.rec.box.Color3 = OBJ.colors.Items
					if not e.rec.box.Visible then e.rec.box.Visible = true end
				end
			else
				if e.rec.hl and e.rec.hl.Parent and e.rec.hl.Enabled then e.rec.hl.Enabled = false end
				if e.rec.box and e.rec.box.Visible then e.rec.box.Visible = false end
			end
		end
	end

	local function rescanAll()
		for inst, rec in pairs(reg) do
			if rec.entry then applyReg(inst, rec.entry) end
		end
		for tool in pairs(items) do
			applyItem(tool)
		end
		pcall(cullFar)
	end

	local accObj = 0
	local function stopObjSupLoop()
		if supConn then
			pcall(function() supConn:Disconnect() end)
			supConn = nil
		end
	end
	local function startObjSupLoop()
		if supConn then return end
		accObj = 0
		supConn = rs.Heartbeat:Connect(function(dt)
			if _G.__CS_KILLED or not csAlive then
				stopObjSupLoop()
				pcall(function() OBJ.shutdown() end)
				return
			end
			if not (OBJ.master or OBJ.itemsOn) then
				stopObjSupLoop()
				return
			end
			accObj += dt
			if accObj < 0.5 then return end
			accObj = 0
			pcall(ensureConns)
			pcall(cullFar)
		end)
	end
	local function syncObjActiveState()
		if not (OBJ.master or OBJ.itemsOn) then
			stopObjSupLoop()
			detachConns()
			ingame = nil
			scannedMasterFor = nil
			scannedItemsFor = nil
			setTagLoop(false)
		else
			startObjSupLoop()
			setTagLoop(OBJ.tagsOn)
		end
	end
	function OBJ.setMaster(v)
		OBJ.master = v and true or false
		if not OBJ.master then
			clearRegAll()
			scannedMasterFor = nil
		else
			pcall(ensureConns)
		end
		rescanAll()
		syncObjActiveState()
	end
	function OBJ.setItems(v)
		OBJ.itemsOn = v and true or false
		if not OBJ.itemsOn then
			clearItemsAll()
			scannedItemsFor = nil
		else
			pcall(ensureConns)
		end
		rescanAll()
		syncObjActiveState()
	end
	local OBJ_TYPE_MAP = {
		["Graffiti"] = "Graffiti",
		["Taph Traps"] = "TaphTrap",
		["Rituals"] = "Ritual",
		["Builderman"] = "Builderman",
		["Azure Traps"] = "AzureTrap",
	}
	function OBJ.setType(k, v)
		local want = v and true or false
		local was = OBJ.perType[k]
		OBJ.perType[k] = want
		if OBJ.master and want and not was then
			scannedMasterFor = nil
			pcall(ensureConns)
		end
		rescanAll()
	end
	function OBJ.setTypes(o)
		local sel = {}
		if type(o) == "table" then
			for k, v in pairs(o) do
				if type(k) == "number" and type(v) == "string" then sel[v] = true
				elseif v == true and type(k) == "string" then sel[k] = true end
			end
		end
		local needEnsure = false
		for label, internalKey in pairs(OBJ_TYPE_MAP) do
			local want = (sel[label] == true or sel[internalKey] == true)
			local was = OBJ.perType[internalKey]
			OBJ.perType[internalKey] = want
			if OBJ.master and want and not was then
				needEnsure = true
			end
		end
		if needEnsure then
			scannedMasterFor = nil
			pcall(ensureConns)
		end
		rescanAll()
	end
	function OBJ.setTags(v)
		OBJ.tagsOn = v and true or false
		setTagLoop(OBJ.tagsOn and (OBJ.master or OBJ.itemsOn))
		rescanAll()
	end
	function OBJ.setAzure(v)
		OBJ.azureRadius = v and true or false
		rescanAll()
	end
	function OBJ.setColor(k, c)
		OBJ.colors[k] = c
		rescanAll()
	end
	OBJ.syncOpacity = rescanAll
	function OBJ.shutdown()
		stopObjSupLoop()
		setTagLoop(false)
		clearRegAll()
		clearItemsAll()
		detachConns()
		ingame = nil
		scannedMasterFor = nil
		scannedItemsFor = nil
	end
end
do
	local ITEM_MAP = {
		master = false,
		graffiti = false,
		fruits = false,
		candy = false,
		pumpkin = false,
		showDist = false,
	}
	rawset(_G, "CS_ITEM_MAP", ITEM_MAP)

	local ITEM_META = {
		["Blueberries"] = { color = Color3.fromRGB(80, 140, 255), icon = "?", name = "Blueberries" },
		["Cherries"] = { color = Color3.fromRGB(255, 50, 70), icon = "?", name = "Cherries" },
		["Grapes"] = { color = Color3.fromRGB(180, 70, 240), icon = "?", name = "Grapes" },
		["Lemons"] = { color = Color3.fromRGB(255, 240, 50), icon = "?", name = "Lemons" },
		["Mangos"] = { color = Color3.fromRGB(255, 160, 30), icon = "?", name = "Mangos" },
		["Oranges"] = { color = Color3.fromRGB(255, 120, 0), icon = "?", name = "Oranges" },
		["Passionfruits"] = { color = Color3.fromRGB(200, 100, 180), icon = "?", name = "Passionfruits" },
		["Watermelons"] = { color = Color3.fromRGB(50, 220, 90), icon = "?", name = "Watermelons" },
		["Fruit"] = { color = Color3.fromRGB(255, 140, 0), icon = "?", name = "Fruit" },
		["Wipe"] = { color = Color3.fromRGB(255, 105, 180), icon = "?", name = "Wipe" },
		["Spray Bottle"] = { color = Color3.fromRGB(0, 220, 255), icon = "?", name = "Spray Bottle" },
		["C00lCandy"] = { color = Color3.fromRGB(255, 80, 190), icon = "?", name = "Candy" },
		["Pumpkin"] = { color = Color3.fromRGB(255, 125, 20), icon = "?", name = "Pumpkin" },
	}

	local rs = game:GetService("RunService")
	local players = game:GetService("Players")

	local activeEntries = {}
	local mapConns = {}
	local heartbeatConn = nil
	local accTime = 0

	local function getTargetPart(inst)
		return _G.CS_OBJ and _G.CS_OBJ.baseOf and _G.CS_OBJ.baseOf(inst) or nil
	end

	local function isEntryStillValid(inst, rec)
		if not (inst and inst.Parent and inst:IsDescendantOf(workspace)) then
			return false
		end
		local kind = rec and rec.kind
		if kind == "graffiti" then
			if inst:IsA("BasePart") and inst.Transparency >= 0.98 then
				return false
			end
			local prompt = (rec.prompt and rec.prompt.Parent and rec.prompt:IsDescendantOf(inst)) and rec.prompt or inst:FindFirstChildWhichIsA("ProximityPrompt", true)
			if rec then rec.prompt = prompt end
			if not prompt or not prompt.Enabled or prompt.ActionText ~= "Wipe" then
				return false
			end
			return true
		elseif kind == "bottle" then
			local p = inst.Parent
			return p ~= nil and p.Name == "BottleSpawns"
		elseif kind == "fruit" then
			local p = inst.Parent
			return p ~= nil and p.Name == "OrangeFruits"
		elseif kind == "candy" then
			local p = inst.Parent
			return p ~= nil and p.Name == "CurrencySpawns"
		elseif kind == "pumpkin" then
			return inst:FindFirstAncestor("PUMPKINS_SPAWNERS") ~= nil
		end
		return true
	end

	local pendingRootConns = setmetatable({}, { __mode = "k" })
	local trackedIngame, trackedSubMap = nil, nil
	local refreshItemMapEntries

	local function clearPendingRootProp(inst)
		local c = pendingRootConns[inst]
		if c then
			pendingRootConns[inst] = nil
			pcall(function() c:Disconnect() end)
		end
	end

	local function clearAllPendingRootConns()
		for inst, c in pairs(pendingRootConns) do
			pendingRootConns[inst] = nil
			pcall(function() c:Disconnect() end)
		end
	end

	local function clearRecord(inst)
		clearPendingRootProp(inst)
		local rec = activeEntries[inst]
		if not rec then return end
		if rec.conn then pcall(function() rec.conn:Disconnect() end) end
		if rec.extraConns then
			for i = #rec.extraConns, 1, -1 do
				local c = rec.extraConns[i]
				rec.extraConns[i] = nil
				pcall(function() c:Disconnect() end)
			end
		end
		if rec.hl then pcall(function() rec.hl:Destroy() end) end
		if rec.bb then pcall(function() rec.bb:Destroy() end) end
		activeEntries[inst] = nil
	end

	local function createAdornment(inst, metaKey, kind)
		if activeEntries[inst] then return end
		if kind == "graffiti" and inst:IsA("BasePart") and inst.Transparency >= 0.98 then return end
		local part = getTargetPart(inst)
		if kind == "candy" or kind == "pumpkin" then
			local root = inst:FindFirstChild("Root")
			if root and root:IsA("BasePart") then part = root end
		end
		if not part then return end

		local meta = ITEM_META[metaKey] or { color = Color3.fromRGB(255, 140, 0), icon = "?", name = metaKey }
		local color = meta.color
		local name = meta.name
		local icon = meta.icon
		local baseText = string.format("%s %s", icon, name)

		local hl = Instance.new("Highlight")
		hl.Name = "NP_MapItemHL"
		hl.Adornee = (inst:IsA("Tool") and part) or inst
		hl.FillColor = color
		hl.FillTransparency = espT(0.82)
		hl.OutlineColor = color
		hl.OutlineTransparency = espT(0.55)
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.Enabled = false
		hl.Parent = inst

		local bb = Instance.new("BillboardGui")
		bb.Name = "NP_MapItemBB"
		bb.Adornee = part
		bb.Size = UDim2.fromOffset(96, 22)
		bb.StudsOffsetWorldSpace = Vector3.new(0, 1.6, 0)
		bb.AlwaysOnTop = true
		bb.MaxDistance = 260

		local tl = Instance.new("TextLabel")
		tl.Name = "CardLabel"
		tl.Size = UDim2.fromScale(1, 1)
		tl.BackgroundColor3 = Color3.fromRGB(12, 12, 16)
		tl.BackgroundTransparency = 0.28
		tl.Font = Enum.Font.GothamBold
		tl.TextScaled = false
		tl.TextSize = 11
		tl.TextColor3 = Color3.fromRGB(255, 255, 255)
		tl.TextStrokeTransparency = 0.55
		tl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
		tl.Text = baseText

		local uiScale = Instance.new("UIScale")
		uiScale.Name = "DistScale"
		uiScale.Scale = 0.85
		uiScale.Parent = tl

		local corner = Instance.new("UICorner")
		corner.CornerRadius = UDim.new(0, 5)
		corner.Parent = tl

		local stroke = Instance.new("UIStroke")
		stroke.Color = color
		stroke.Thickness = 1
		stroke.Transparency = 0.35
		stroke.Parent = tl

		tl.Parent = bb
		bb.Parent = inst

		local extraConns = {}
		local prompt = (kind == "graffiti") and inst:FindFirstChildWhichIsA("ProximityPrompt", true) or nil
		local rec = {
			inst = inst,
			part = part,
			name = name,
			icon = icon,
			baseText = baseText,
			color = color,
			kind = kind,
			hl = hl,
			bb = bb,
			tl = tl,
			scale = uiScale,
			_lastScale = 0.85,
			_lastDistM = nil,
			_showingDist = false,
			prompt = prompt,
			extraConns = extraConns,
		}

		local function checkNow()
			if activeEntries[inst] and not isEntryStillValid(inst, rec) then
				clearRecord(inst)
			end
		end

		rec.conn = inst.AncestryChanged:Connect(checkNow)
		if kind == "graffiti" then
			if inst:IsA("BasePart") then
				extraConns[#extraConns + 1] = inst:GetPropertyChangedSignal("Transparency"):Connect(checkNow)
			end
			if prompt then
				extraConns[#extraConns + 1] = prompt.AncestryChanged:Connect(checkNow)
				extraConns[#extraConns + 1] = prompt:GetPropertyChangedSignal("Enabled"):Connect(checkNow)
				extraConns[#extraConns + 1] = prompt:GetPropertyChangedSignal("ActionText"):Connect(checkNow)
				extraConns[#extraConns + 1] = prompt.Triggered:Connect(function()
					task.defer(checkNow)
				end)
			end
		end

		activeEntries[inst] = rec
	end

	-- [HW] Global Map-Item Highlight cap (HW_HL_CAP = 6 across all activeEntries)
	local HW_HL_CAP = 6
	local hwList = {}
	local lastKiller = nil

	local function hwByDist(a, b)
		return a.dist < b.dist
	end

	local function imIsKiller()
		local lp = players.LocalPlayer
		local ch = lp and lp.Character
		local par = ch and ch.Parent
		return par ~= nil and par.Name == "Killers"
	end

	local function hwKindOf(inst)
		if not inst:IsA("Model") then return nil end
		local nm = inst.Name
		if nm == "C00lCandy" then
			local p = inst.Parent
			if p and p.Name == "CurrencySpawns" then return "candy" end
		elseif nm == "Pumpkin" then
			if inst:FindFirstAncestor("PUMPKINS_SPAWNERS") then return "pumpkin" end
		end
		return nil
	end

	local function hwTry(inst)
		if not ITEM_MAP.master or activeEntries[inst] or not inst.Parent then return end
		local kind = hwKindOf(inst)
		if kind == "candy" then
			if not ITEM_MAP.candy or imIsKiller() then return end
		elseif kind == "pumpkin" then
			if not ITEM_MAP.pumpkin or not imIsKiller() then return end
		else
			return
		end
		if inst:FindFirstChild("Root") then
			clearPendingRootProp(inst)
			createAdornment(inst, kind == "candy" and "C00lCandy" or "Pumpkin", kind)
			if refreshItemMapEntries then refreshItemMapEntries() end
			return
		end
		if pendingRootConns[inst] then return end
		local c
		c = inst.ChildAdded:Connect(function(ch)
			if ch.Name == "Root" then
				clearPendingRootProp(inst)
				task.defer(hwTry, inst)
			end
		end)
		pendingRootConns[inst] = c
	end

	refreshItemMapEntries = function()
		local lp = players.LocalPlayer
		local char = lp and lp.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local myPos = hrp and hrp.Position
		if not myPos then
			local cam = workspace.CurrentCamera
			myPos = cam and cam.CFrame.Position
		end
		table.clear(hwList)

		for inst, rec in pairs(activeEntries) do
			if not isEntryStillValid(inst, rec) then
				clearRecord(inst)
			else
				local part = rec.part
				if not part or not part.Parent then
					part = getTargetPart(inst)
					rec.part = part
					if rec.bb then rec.bb.Adornee = part end
				end
				if part and rec.tl then
					local d = myPos and (part.Position - myPos).Magnitude or nil
					rec.dist = d or math.huge
					if d == nil or d <= 180 then
						hwList[#hwList + 1] = rec
					elseif rec.hl and rec.hl.Enabled then
						rec.hl.Enabled = false
					end
					if rec.scale and d and d <= 260 then
						local newScale = math.clamp(0.90 - d / 260, 0.50, 0.90)
						if math.abs((rec._lastScale or 0) - newScale) >= 0.02 then
							rec._lastScale = newScale
							rec.scale.Scale = newScale
						end
					end
					if ITEM_MAP.showDist and d then
						local distM = math.floor(d + 0.5)
						if rec._lastDistM ~= distM or not rec._showingDist then
							rec._lastDistM = distM
							rec._showingDist = true
							rec.tl.Text = string.format("%s [%dm]", rec.baseText, distM)
						end
					elseif rec._showingDist then
						rec._showingDist = false
						rec._lastDistM = nil
						rec.tl.Text = rec.baseText
					end
				end
			end
		end

		local nHw = #hwList
		if nHw > 0 then
			if nHw > HW_HL_CAP then table.sort(hwList, hwByDist) end
			for i = 1, nHw do
				local hwHl = hwList[i].hl
				local hwWant = i <= HW_HL_CAP
				if hwHl and hwHl.Enabled ~= hwWant then hwHl.Enabled = hwWant end
			end
			table.clear(hwList)
		end
	end

	local function scanItems()
		if not (ITEM_MAP.master and (ITEM_MAP.graffiti or ITEM_MAP.fruits or ITEM_MAP.candy or ITEM_MAP.pumpkin)) then
			for inst in pairs(activeEntries) do
				clearRecord(inst)
			end
			return
		end

		local mapFolder = workspace:FindFirstChild("Map")
		local ingame = mapFolder and mapFolder:FindFirstChild("Ingame")
		trackedIngame = ingame
		if not ingame then
			trackedSubMap = nil
			for inst in pairs(activeEntries) do
				clearRecord(inst)
			end
			return
		end

		local currentMap = ingame:FindFirstChild("Map")
		trackedSubMap = currentMap
		if not currentMap then return end

		if ITEM_MAP.master and ITEM_MAP.graffiti then
			local graffitiFolder = currentMap:FindFirstChild("Graffiti")
			if graffitiFolder then
				for _, child in ipairs(graffitiFolder:GetChildren()) do
					if child:IsA("BasePart") and child.Transparency < 0.98 then
						local prompt = child:FindFirstChildWhichIsA("ProximityPrompt", true)
						if prompt and prompt.Enabled and prompt.ActionText == "Wipe" then
							createAdornment(child, "Wipe", "graffiti")
						end
					end
				end
			end

			local bottleSpawns = currentMap:FindFirstChild("BottleSpawns")
			if bottleSpawns then
				for _, child in ipairs(bottleSpawns:GetChildren()) do
					if child:IsA("Tool") or child.Name:find("SprayBottle") then
						createAdornment(child, "Spray Bottle", "bottle")
					end
				end
			end
		else
			for inst, rec in pairs(activeEntries) do
				if rec.kind == "graffiti" or rec.kind == "bottle" then
					clearRecord(inst)
				end
			end
		end

		if ITEM_MAP.master and ITEM_MAP.fruits then
			local fruitsFolder = currentMap:FindFirstChild("OrangeFruits")
			if fruitsFolder then
				for _, child in ipairs(fruitsFolder:GetChildren()) do
					if child:IsA("Tool") or child:IsA("Model") or child:IsA("BasePart") then
						createAdornment(child, child.Name, "fruit")
					end
				end
			end
		else
			for inst, rec in pairs(activeEntries) do
				if rec.kind == "fruit" then
					clearRecord(inst)
				end
			end
		end

		local killerNow = imIsKiller()
		lastKiller = killerNow
		if ITEM_MAP.master and ITEM_MAP.candy and not killerNow then
			local candyFolder = currentMap:FindFirstChild("CurrencySpawns")
			if candyFolder then
				for _, child in ipairs(candyFolder:GetChildren()) do
					hwTry(child)
				end
			end
		else
			for inst, rec in pairs(activeEntries) do
				if rec.kind == "candy" then
					clearRecord(inst)
				end
			end
		end

		if ITEM_MAP.master and ITEM_MAP.pumpkin and killerNow then
			local pumpkinFolder = currentMap:FindFirstChild("PUMPKINS_SPAWNERS")
			if pumpkinFolder then
				for _, d in ipairs(pumpkinFolder:GetDescendants()) do
					if d.Name == "Pumpkin" then
						hwTry(d)
					end
				end
			end
		else
			for inst, rec in pairs(activeEntries) do
				if rec.kind == "pumpkin" then
					clearRecord(inst)
				end
			end
		end

		refreshItemMapEntries()
	end

	local function hookMapEvents()
		for _, c in ipairs(mapConns) do pcall(function() c:Disconnect() end) end
		table.clear(mapConns)
		clearAllPendingRootConns()

		local mapFolder = workspace:FindFirstChild("Map")
		local ingame = mapFolder and mapFolder:FindFirstChild("Ingame")
		trackedIngame = ingame
		trackedSubMap = ingame and ingame:FindFirstChild("Map") or nil
		if not ingame then return end

		table.insert(mapConns, ingame.DescendantAdded:Connect(function(d)
			local hwNm = d.Name
			if hwNm == "C00lCandy" or hwNm == "Pumpkin" then
				if ITEM_MAP.master and (ITEM_MAP.candy or ITEM_MAP.pumpkin) then
					task.defer(hwTry, d)
				end
				return
			end
			if not (ITEM_MAP.master and (ITEM_MAP.graffiti or ITEM_MAP.fruits)) then return end
			local p = d.Parent
			local pName = p and p.Name or ""
			local isCand = d:IsA("ProximityPrompt")
				or pName == "BottleSpawns"
				or pName == "OrangeFruits"
				or d.Name == "Mouth"
				or d.Name:find("SprayBottle") ~= nil
			if not isCand then return end
			task.defer(function()
				if not d.Parent then return end
				if ITEM_MAP.graffiti then
					if d:IsA("ProximityPrompt") and d.Enabled and d.ActionText == "Wipe" and d.Parent and d.Parent:IsA("BasePart") and d.Parent.Transparency < 0.98 then
						createAdornment(d.Parent, "Wipe", "graffiti")
					elseif (d:IsA("Tool") or d.Name:find("SprayBottle")) and d:IsDescendantOf(ingame) then
						local p2 = d.Parent
						if p2 and p2.Name == "BottleSpawns" then
							createAdornment(d, "Spray Bottle", "bottle")
						end
					end
				end
				if ITEM_MAP.fruits then
					local p2 = d.Parent
					if p2 and p2.Name == "OrangeFruits" then
						createAdornment(d, d.Name, "fruit")
					end
				end
				refreshItemMapEntries()
			end)
		end))

		table.insert(mapConns, ingame.DescendantRemoving:Connect(function(d)
			clearPendingRootProp(d)
			if activeEntries[d] then
				clearRecord(d)
			end
		end))
	end

	local function updateLoop(dt)
		if _G.__CS_KILLED or not csAlive then
			ITEM_MAP.shutdown()
			return
		end

		if not ITEM_MAP.master then return end

		accTime += dt
		if accTime < 0.25 then return end
		accTime = 0

		local mapFolder = workspace:FindFirstChild("Map")
		local curIng = mapFolder and mapFolder:FindFirstChild("Ingame")
		local curSubMap = curIng and curIng:FindFirstChild("Map")
		local killerNow = imIsKiller()
		if curIng ~= trackedIngame then
			trackedIngame = curIng
			trackedSubMap = curSubMap
			lastKiller = killerNow
			hookMapEvents()
			scanItems()
			return
		elseif curSubMap ~= trackedSubMap or killerNow ~= lastKiller then
			trackedSubMap = curSubMap
			lastKiller = killerNow
			scanItems()
			return
		end

		refreshItemMapEntries()
	end

	function ITEM_MAP.setMaster(v)
		ITEM_MAP.master = v and true or false
		if ITEM_MAP.master then
			hookMapEvents()
			scanItems()
			if not heartbeatConn then
				heartbeatConn = rs.Heartbeat:Connect(updateLoop)
			end
		else
			for _, c in ipairs(mapConns) do pcall(function() c:Disconnect() end) end
			table.clear(mapConns)
			clearAllPendingRootConns()
			trackedIngame, trackedSubMap = nil, nil
			for inst in pairs(activeEntries) do clearRecord(inst) end
			if heartbeatConn then
				heartbeatConn:Disconnect()
				heartbeatConn = nil
			end
		end
	end

	function ITEM_MAP.setGraffiti(v)
		ITEM_MAP.graffiti = v and true or false
		scanItems()
	end

	function ITEM_MAP.setFruits(v)
		ITEM_MAP.fruits = v and true or false
		scanItems()
	end

	function ITEM_MAP.setCandy(v)
		ITEM_MAP.candy = v and true or false
		scanItems()
	end

	function ITEM_MAP.setPumpkin(v)
		ITEM_MAP.pumpkin = v and true or false
		scanItems()
	end

	function ITEM_MAP.setShowDist(v)
		ITEM_MAP.showDist = v and true or false
		if ITEM_MAP.master then
			refreshItemMapEntries()
		end
	end

	function ITEM_MAP.syncOpacity()
		local fT, oT = espT(0.82), espT(0.55)
		for _, rec in pairs(activeEntries) do
			if rec.hl and rec.hl.Parent then
				rec.hl.FillTransparency = fT
				rec.hl.OutlineTransparency = oT
			end
		end
	end

	local mapWatchConn = nil
	function ITEM_MAP.shutdown()
		if heartbeatConn then
			pcall(function() heartbeatConn:Disconnect() end)
			heartbeatConn = nil
		end
		if mapWatchConn then
			pcall(function() mapWatchConn:Disconnect() end)
			mapWatchConn = nil
		end
		for _, c in ipairs(mapConns) do pcall(function() c:Disconnect() end) end
		table.clear(mapConns)
		clearAllPendingRootConns()
		trackedIngame, trackedSubMap = nil, nil
		for inst in pairs(activeEntries) do clearRecord(inst) end
		table.clear(activeEntries)
	end

	local function checkMapIngame()
		local mapF = workspace:FindFirstChild("Map")
		if mapF then
			if mapWatchConn then mapWatchConn:Disconnect() end
			mapWatchConn = mapF.ChildAdded:Connect(function(c)
				if c.Name == "Ingame" and ITEM_MAP.master then
					task.wait(1)
					if not (ITEM_MAP.master and csAlive and not _G.__CS_KILLED) then return end
					hookMapEvents()
					scanItems()
				end
			end)
		end
	end
	pcall(checkMapIngame)
end
do
	local P = { on = false, color = Color3.fromRGB(255, 60, 60) }
	rawset(_G, "CS_PROJ", P)
	local rs = game:GetService("RunService")
	local m1, m2 = nil, nil
	local markers = {}
	local projFolder = nil

	local function ensureProjFolder()
		if projFolder and projFolder.Parent then return projFolder end
		projFolder = workspace:FindFirstChild("CSProjLines")
		if not projFolder then
			projFolder = Instance.new("Folder")
			projFolder.Name = "CSProjLines"
			projFolder.Parent = workspace
		end
		return projFolder
	end

	local function clearAll()
		for id, entry in pairs(markers) do
			if type(entry) == "table" and entry.part then
				pcall(function() entry.part:Destroy() end)
			end
			markers[id] = nil
		end
	end

	local function ensureMods()
		if m1 and m2 then return true end
		local ok1, r1 = pcall(function() return require(game:GetService("ReplicatedStorage").Systems.Player.Game.ProjectileReplication) end)
		local ok2, r2 = pcall(function() return require(game:GetService("ReplicatedStorage").Modules.Gameplay.PredictProjectile) end)
		if ok1 and type(r1) == "table" and type(r1.Projectiles) == "table" then m1 = r1 end
		if ok2 and type(r2) == "table" and type(r2.FindLeadShot) == "function" then m2 = r2 end
		return m1 ~= nil
	end

	local projRayParams = RaycastParams.new()
	projRayParams.FilterType = Enum.RaycastFilterType.Exclude
	projRayParams.IgnoreWater = true
	projRayParams.RespectCanCollide = true
	local projFilter = {}
	local lastProjPf, lastProjFolder, lastProjCam = nil, nil, nil

	local function refreshProjRayFilter()
		local pf = workspace:FindFirstChild("Players")
		local f = ensureProjFolder()
		local cam = workspace.CurrentCamera
		if pf ~= lastProjPf or f ~= lastProjFolder or cam ~= lastProjCam then
			lastProjPf, lastProjFolder, lastProjCam = pf, f, cam
			table.clear(projFilter)
			if pf then projFilter[#projFilter + 1] = pf end
			if f then projFilter[#projFilter + 1] = f end
			if visFolder then projFilter[#projFilter + 1] = visFolder end
			if a742pFolder then projFilter[#projFilter + 1] = a742pFolder end
			if cam then projFilter[#projFilter + 1] = cam end
			projRayParams.FilterDescendantsInstances = projFilter
		end
	end

	local function landingOf(p)
		local cf = p.InitialCFrame
		local vel = p.InitialVelocity
		if typeof(cf) ~= "CFrame" or typeof(vel) ~= "Vector3" then return nil end
		local pos = cf.Position
		local g = math.abs(tonumber(p.Gravity) or 0)
		refreshProjRayFilter()
		local prev = pos
		local steps = 18
		local maxT = math.clamp(tonumber(p.Lifetime) or 5.5, 4.0, 7.0)
		for i = 1, steps do
			local t = (i / steps) * maxT
			local nxt = pos + vel * t - Vector3.new(0, 0.5 * g * t * t, 0)
			local seg = nxt - prev
			if seg.Magnitude > 0.05 then
				local hit = workspace:Raycast(prev, seg, projRayParams)
				if hit then
					return hit.Position
				end
			end
			prev = nxt
		end
		return prev
	end

	local function projPoll()
		if not P.on then return end
		if not ensureMods() then return end
		local live = m1.Projectiles
		if next(live) == nil and next(markers) == nil then return end
		local liveN = 0
		for _ in pairs(live) do liveN += 1 end
		local maxAge = tonumber(P.maxAge) or 5.0
		local nowP = os.clock()
		for id, entry in pairs(markers) do
			if live[id] == nil then
				if type(entry) == "table" and entry.part then
					pcall(function() entry.part:Destroy() end)
				end
				markers[id] = nil
			elseif type(entry) == "table" then
				local age = nowP - (entry.birth or nowP)
				if age >= maxAge then
					if entry.part then
						pcall(function() entry.part:Destroy() end)
					end
					markers[id] = false
				else
					local ratio = math.clamp(age / maxAge, 0, 1)
					local fade = ratio * ratio
					local pt = entry.part
					local ad = entry.ad
					if pt and pt.Parent then
						pt.Color = P.color
						pt.Transparency = 0.5 + (0.5 * fade)
					end
					if ad and ad.Parent then
						ad.Color3 = P.color
						ad.Transparency = 0.4 + (0.6 * fade)
					end
				end
			end
		end
		for id, p in pairs(live) do
			if markers[id] == nil and type(p) == "table" then
				local land = nil
				pcall(function() land = landingOf(p) end)
				if land then
					local pos = p.InitialCFrame.Position
					local thick = 0.8
					pcall(function()
						local m = p.Model
						if m then
							if m:IsA("Model") then
								local es = m:GetExtentsSize()
								thick = math.max(es.X, es.Y)
							elseif m:IsA("BasePart") then
								thick = math.max(m.Size.X, m.Size.Y)
							end
						end
					end)
					thick = math.clamp(thick, 0.8, 6) * 1.2
					local mag = (land - pos).Magnitude
					local part = Instance.new("Part")
					part.Name = "NP_ProjLine_" .. tostring(id)
					part.Anchored = true
					part.CanCollide = false
					part.CanQuery = false
					part.CanTouch = false
					part.CastShadow = false
					part.Size = Vector3.new(thick, thick, mag)
					part.CFrame = CFrame.lookAt(pos, land) * CFrame.new(0, 0, -mag / 2)
					part.Material = Enum.Material.Neon
					part.Color = P.color
					part.Transparency = 0.5
					pcall(function() part.Parent = ensureProjFolder() end)
					local ad = Instance.new("BoxHandleAdornment")
					ad.Size = part.Size
					ad.AlwaysOnTop = true
					ad.ZIndex = 10
					ad.Adornee = part
					ad.CFrame = CFrame.new()
					ad.Color3 = P.color
					ad.Transparency = 0.4
					ad.Parent = part
					markers[id] = { part = part, ad = ad, birth = nowP }
				end
			end
		end
		local mc = 0
		for _ in pairs(markers) do mc += 1 end
		P.dbg = { t = nowP, n = liveN, m = mc }
	end

	local projAcc = 0
	local function stopProjLoop()
		if P.hbConn then
			pcall(function() P.hbConn:Disconnect() end)
			P.hbConn = nil
		end
	end
	local function startProjLoop()
		if P.hbConn then return end
		projAcc = 0
		P.hbConn = rs.Heartbeat:Connect(function(dt)
			if _G.__CS_KILLED or not csAlive then
				pcall(function() P.shutdown() end)
				return
			end
			if not P.on then
				stopProjLoop()
				return
			end
			projAcc += (dt or 0.016)
			if projAcc < 0.033 then return end
			projAcc = 0
			pcall(projPoll)
		end)
	end
	function P.set(v)
		P.on = v and true or false
		if P.on then
			startProjLoop()
		else
			stopProjLoop()
			clearAll()
		end
	end
	function P.setColor(c)
		P.color = c
	end
	function P.shutdown()
		P.on = false
		stopProjLoop()
		clearAll()
		if projFolder then
			pcall(function() projFolder:Destroy() end)
			projFolder = nil
		end
		lastProjPf, lastProjFolder, lastProjCam = nil, nil, nil
	end
end
do
	local r24ok, r24err = pcall(function()
	local W = { on = false }
	rawset(_G, "CS_WINDUP", W)
	local rs = game:GetService("RunService")
	local hbConn = nil
	local folder = nil
	local reg = {}
	local acc = 0
	local speedCache = {}

	local COL = Color3.fromRGB(255, 185, 45)
	local COL_RING = Color3.fromRGB(255, 155, 45)
	local COL_TRAIL = Color3.fromRGB(90, 205, 255)
	local CHEST = Vector3.new(0, 0, -2)
	local SCAN = 0.45
	local CAP = 650
	local SIXBOX = 4
	local V8DT = 1 / 30

	-- TO tbl10-windup (ability generic duy nhat trong TO)
	local GENERIC = {
		c00lkidd = {},
		["1x1x1x1"] = {
			MassInfection = { Windup = 1.7, SpeedKey = "MassInfectionShockwaveSpeed", Speed = 104, LifetimeKey = "MassInfectionShockwaveLifetime", Lifetime = 6, Animation = "99050723653468", TemplateKey = "ShockwaveTemplate" },
			Entanglement = { Windup = 0.75, SpeedKey = "EntanglementSpeed", Speed = 125, LifetimeKey = "EntanglementLifetime", Lifetime = 1, Animation = "133272604443790", TemplateKey = "SwordsTemplate" },
		},
	}
	local NAMED = { Nosferatu = true, Chance = true, Sixer = true, JohnDoe = true, JoshDoe = true }

	local function newFolder()
		if folder and folder.Parent then return end
		folder = Instance.new("Folder")
		folder.Name = "ProjectileWindupPreview"
		folder.Parent = workspace
	end

	local function visClear(v)
		if v and v.Box and v.Box.Visible then
			v.Box.Visible = false
		end
	end

	local function visDestroy(v)
		if not v then return end
		if v.Part then
			pcall(function() v.Part:Destroy() end)
		end
		v.Part = nil
		v.Box = nil
	end

	-- v6 TO: Part "EstimatedWindup" (transparency 1) + BoxHandleAdornment "ApproximateDirection" (0.45 / Z10 / AlwaysOnTop)
	local function visDraw(v, c, m)
		local h = (m - c).Magnitude
		if h < 0.01 then
			visClear(v)
			return
		end
		if not (v.Part and v.Part.Parent and v.Box and v.Box.Parent) then
			if v.Part then visDestroy(v) end
			local p = Instance.new("Part")
			p.Name = "EstimatedWindup"
			p.Anchored = true
			p.CanCollide = false
			p.CanQuery = false
			p.CanTouch = false
			p.CastShadow = false
			p.Transparency = 1
			local pf = folder
			pcall(function() p.Parent = (pf and pf.Parent) and pf or workspace end)
			local ad = Instance.new("BoxHandleAdornment")
			ad.Name = "ApproximateDirection"
			ad.Adornee = p
			ad.AlwaysOnTop = true
			ad.ZIndex = 10
			ad.Color3 = v.Color or COL
			ad.Transparency = 0.45
			ad.Parent = p
			v.Part = p
			v.Box = ad
		end
		local dir = (m - c) / h
		local up = Vector3.new(0, 1, 0)
		if math.abs(dir:Dot(up)) > 0.99 then up = Vector3.new(1, 0, 0) end
		local sz = Vector3.new(v.Width, v.Height, h)
		v.Part.Size = sz
		v.Part.CFrame = CFrame.lookAt(c, m, up) * CFrame.new(0, 0, -h / 2)
		v.Box.Size = sz
		local wantCol = v.Color or COL
		if v.Box.Color3 ~= wantCol then v.Box.Color3 = wantCol end
		if not v.Box.Visible then v.Box.Visible = true end
	end

	-- fn19 TO
	local function visNew(entry, color, thick)
		local v = { Width = thick, Height = thick, Color = color }
		table.insert(entry.Visuals, v)
		return v
	end

	-- fn22 TO
	local function visGet(entry, key, w, h)
		local v = entry.Visuals[key]
		if not v then
			v = { Color = COL }
			entry.Visuals[key] = v
		end
		v.Width = w
		v.Height = h
		return v
	end

	local windupAnimIds = setmetatable({}, { __mode = "k" })
	local function getWindupTrackId(tr)
		local an = tr and tr.Animation
		if not an then return nil end
		local id = windupAnimIds[an]
		if id ~= nil then
			return id ~= false and id or nil
		end
		local m = tostring(an.AnimationId or ""):match("%d+")
		windupAnimIds[an] = m or false
		return m
	end

	-- fn18 TO (Cat pool hide & state reset)
	local function catClear(e)
		if e._cleared then return end
		e._cleared = true
		for _, v in ipairs(e.Visuals) do
			visClear(v)
		end
		e.TrailCount = 0
		e.LastPosition = nil
		e.LastTrail = nil
		e.Started = nil
		e.Velocity = nil
		e.Phase = nil
		e.DrawAcc = V8DT
		e._tracksCached = false
		e._startT, e._loopT, e._endT = nil, nil, nil
	end

	local function catDestroy(e)
		for _, v in ipairs(e.Visuals) do
			visDestroy(v)
		end
		table.clear(e.Visuals)
		e.Line = nil
		e.Ring = nil
		e.TrailPool = nil
		e.TrailCount = 0
		e._cleared = true
	end

	-- fn21 TO (Extra pool hide & state reset)
	local function extraClear(e)
		if e._cleared then return end
		e._cleared = true
		for _, v in pairs(e.Visuals) do
			visClear(v)
		end
		e.ChargeStart = nil
		e.DashStart = nil
		e.ChanceStartAt = nil
		e.ChanceTrack = nil
		e.ChanceLastPos = nil
		e.ChanceStallTime = 0
		e.Accum = V8DT
		e._spikeDrawn = false
		e._lastSpikePos = nil
		e._lastSpikeDir = nil
		e._tracksCached = false
		e._mainT, e._startT, e._loopT, e._stopped = nil, nil, nil, false
	end

	local function extraDestroy(e)
		for _, v in pairs(e.Visuals) do
			visDestroy(v)
		end
		table.clear(e.Visuals)
		e._cleared = true
	end

	-- fn20 TO: ring 40 doan quanh Radius tai diem du doan
	local function ringDraw(e, center)
		if not e.Ring then
			e.Ring = {}
			for i = 1, 40 do
				e.Ring[i] = visNew(e, COL_RING, 0.22)
			end
		end
		for i = 1, 40 do
			local a1 = (i - 1) * math.pi * 2 / 40
			local a2 = i * math.pi * 2 / 40
			local p1 = center + Vector3.new(math.cos(a1), 0, math.sin(a1)) * e.Radius
			local p2 = center + Vector3.new(math.cos(a2), 0, math.sin(a2)) * e.Radius
			visDraw(e.Ring[i], p1, p2)
		end
	end

	-- v7 TO (Cat / Nosferatu Spire): phase Windup -> Moving, du-bao velocity, ring + trail
	local function catStep(e, mdl, root, hum, tracks, dt, sampledNow)
		if not root or not root:IsA("BasePart") or not hum or hum.Health <= 0 or not mdl:IsDescendantOf(workspace) then
			catClear(e)
			return
		end
		local startT, loopT, endT
		if sampledNow or not e._tracksCached then
			for _, tr in ipairs(tracks) do
				local id = getWindupTrackId(tr)
				if id and tr.IsPlaying and tr.WeightTarget > 0 then
					if e.StartIds[id] then startT = tr end
					if e.LoopIds[id] then loopT = tr end
					if e.EndIds[id] then endT = tr end
				end
			end
			e._startT, e._loopT, e._endT = startT, loopT, endT
			e._tracksCached = true
		else
			startT, loopT, endT = e._startT, e._loopT, e._endT
			if startT and not startT.IsPlaying then startT = nil e._startT = nil end
			if loopT and not loopT.IsPlaying then loopT = nil e._loopT = nil end
			if endT and not endT.IsPlaying then endT = nil e._endT = nil end
		end
		if endT or not (startT or loopT) then
			catClear(e)
			return
		end
		local phase = loopT and "Moving" or "Windup"
		if e.Phase and e.Phase ~= phase then
			catClear(e)
			e._startT, e._loopT, e._endT = startT, loopT, endT
			e._tracksCached = true
		end
		e._cleared = false
		e.Phase = phase
		local pos = root.Position
		local lift = hum.HipHeight + root.Size.Y * 0.5 - 0.12
		local liftVec = Vector3.new(0, lift, 0)
		local flatPos = pos - liftVec
		local look = root.CFrame.LookVector * Vector3.new(1, 0, 1)
		look = if look.Magnitude < 0.001 then Vector3.new(0, 0, -1) else look.Unit
		if not e.Line then e.Line = visNew(e, COL, 0.45) end
		if phase == "Windup" then
			if startT.TimePosition <= e.Windup + 0.2 then
				e.DrawAcc = (e.DrawAcc or V8DT) + dt
				if e.DrawAcc >= V8DT then
					e.DrawAcc = 0
					local ws = speedCache[e.CacheKey] or math.max(0, hum.WalkSpeed)
					local dst = pos + look * math.min(CAP, ws * e.Duration)
					local flatDst = dst - liftVec
					visDraw(e.Line, flatPos, flatDst)
					ringDraw(e, flatDst)
				end
			else
				for _, v in ipairs(e.Visuals) do
					visClear(v)
				end
			end
			return
		end
		local now = os.clock()
		if not e.Started then
			e.Started = now - math.min(loopT.TimePosition, e.Duration)
			e.LastPosition = pos
			e.LastTrail = pos
			e.LastSample = now
			e.TrailPool = e.TrailPool or {}
			e.TrailCount = 0
			e.SpeedSamples = {}
			e.SpeedSampleTime = now
			e.DrawAcc = V8DT
		end
		local el = now - e.Started
		if el > e.Duration + 0.3 then
			for _, v in ipairs(e.Visuals) do
				visClear(v)
			end
			return
		end
		local vel = root.AssemblyLinearVelocity * Vector3.new(1, 0, 1)
		if dt > 0 and dt <= 0.2 and e.LastPosition then
			local inst = (pos - e.LastPosition) * Vector3.new(1, 0, 1) / dt
			if inst.Magnitude > 0.5 then vel = inst end
		end
		e.LastPosition = pos
		if vel.Magnitude > 500 then
			for _, v in ipairs(e.Visuals) do
				visClear(v)
			end
			e.Started = now - e.Duration - 1
			return
		end
		local k = 1 - math.exp(-12 * math.max(dt, 0))
		e.Velocity = e.Velocity and e.Velocity:Lerp(vel, k) or vel
		local remain = math.max(0, e.Duration - el)
		local pred = pos + e.Velocity * remain
		local flatPred = pred - liftVec
		e.DrawAcc = (e.DrawAcc or V8DT) + dt
		if e.DrawAcc >= V8DT then
			e.DrawAcc = 0
			visDraw(e.Line, flatPos, flatPred)
			ringDraw(e, flatPred)
		end
		if el >= 0.2 and el < e.Duration - 0.1 and now - e.SpeedSampleTime >= 0.05 then
			e.SpeedSampleTime = now
			local spd = e.Velocity.Magnitude
			if spd > 1 and spd < 500 then
				if #e.SpeedSamples >= 24 then table.remove(e.SpeedSamples, 1) end
				table.insert(e.SpeedSamples, spd)
				if #e.SpeedSamples >= 5 then
					local srt = table.clone(e.SpeedSamples)
					table.sort(srt)
					speedCache[e.CacheKey] = srt[math.ceil(#srt * 0.7)]
				end
			end
		end
		if now - e.LastSample >= 0.05 and (pos - e.LastTrail).Magnitude >= 0.6 then
			local tc = e.TrailCount or 0
			if tc < 80 then
				tc += 1
				e.TrailCount = tc
				e.TrailPool = e.TrailPool or {}
				local seg = e.TrailPool[tc]
				if not seg then
					seg = visNew(e, COL_TRAIL, 0.3)
					e.TrailPool[tc] = seg
				end
				visDraw(seg, e.LastTrail - liftVec, flatPos)
			end
			e.LastTrail = pos
			e.LastSample = now
		end
	end

	-- v8 TO (Extra): Chance-gun / Sixer-pursuit / c00lkidd-dash / JohnDoe-spike-row (gate 30Hz)
	local function extraStep(e, mdl, root, hum, tracks, dt, sampledNow)
		if not root or not root:IsA("BasePart") or not hum or hum.Health <= 0 or not mdl:IsDescendantOf(workspace) then
			extraClear(e)
			return
		end
		local mainT, startT, loopT
		local stopped = false
		if sampledNow or not e._tracksCached then
			for _, tr in ipairs(tracks) do
				local id = getWindupTrackId(tr)
				if id and tr.IsPlaying and tr.WeightTarget > 0 then
					if e.Ids[id] then mainT = tr end
					if e.StartIds and e.StartIds[id] then startT = tr end
					if e.LoopIds and e.LoopIds[id] then loopT = tr end
					if e.StopIds and e.StopIds[id] then stopped = true end
				end
			end
			e._mainT, e._startT, e._loopT, e._stopped = mainT, startT, loopT, stopped
			e._tracksCached = true
		else
			mainT, startT, loopT, stopped = e._mainT, e._startT, e._loopT, e._stopped == true
			if mainT and not mainT.IsPlaying then mainT = nil e._mainT = nil end
			if startT and not startT.IsPlaying then startT = nil e._startT = nil end
			if loopT and not loopT.IsPlaying then loopT = nil e._loopT = nil end
		end
		if stopped or not mainT or (e.Kind == "Sixer" and mdl:GetAttribute("PursuitState") == "Cancelled") then
			extraClear(e)
			return
		end
		if e.Kind == "Chance" then
			local nowC = os.clock()
			local tPos = mainT.TimePosition
			if e.ChanceIgnoredTrack == mainT and (nowC - (e.ChanceIgnoredAt or 0)) < 15 and tPos >= (e.ChanceIgnoredPos or 0) - 0.05 then
				extraClear(e)
				return
			end
			if e.ChanceTrack ~= mainT or tPos < (e.ChanceLastPos or 0) - 0.08 then
				e.ChanceTrack = mainT
				e.ChanceStartAt = nowC
				e.ChanceLastPos = tPos
				e.ChanceStallTime = 0
				e.ChanceIgnoredTrack = nil
			else
				if math.abs(tPos - (e.ChanceLastPos or 0)) < 0.001 then
					e.ChanceStallTime = (e.ChanceStallTime or 0) + dt
				else
					e.ChanceStallTime = 0
					e.ChanceLastPos = tPos
				end
			end
			if tPos >= 0.9 or (nowC - (e.ChanceStartAt or nowC)) >= 1.15 or (e.ChanceStallTime or 0) >= 0.25 then
				e.ChanceIgnoredTrack = mainT
				e.ChanceIgnoredAt = nowC
				e.ChanceIgnoredPos = tPos
				extraClear(e)
				return
			end
		end
		if e.Kind == "JohnDoe" and mainT.TimePosition >= 3.6 then
			extraClear(e)
			return
		end
		e._cleared = false
		if e.Kind == "Sixer" and not e.ChargeStart then
			e.ChargeStart = os.clock() - (startT and startT.TimePosition or mainT.TimePosition)
		end
		e.Accum += dt
		if e.Accum < V8DT then return end
		e.Accum = 0
		local pivot = mdl.PrimaryPart or root
		local look = pivot.CFrame.LookVector
		local pos = pivot.Position
		if e.Kind == "Chance" then
			visDraw(visGet(e, 1, e.Width, e.Width), pos, pos + look * e.Range)
		elseif e.Kind == "Sixer" then
			local dir = look * Vector3.new(1, 0, 1)
			dir = if dir.Magnitude < 0.001 then Vector3.new(0, 0, -1) else dir.Unit
			local held = math.clamp(os.clock() - e.ChargeStart, e.Hold.Min, e.Hold.Max)
			local spd = (e.BaseSpeed + (e.MaxSpeed - e.BaseSpeed) * (held / math.max(0.001, e.Hold.Max))) * e.Speed
			local dist = math.clamp(spd * e.Length, 0, CAP)
			local hitbox = mdl:FindFirstChild("CollisionHitbox")
			local lift = hitbox and hitbox:IsA("BasePart") and hitbox.Size.Y / 1.6 or hum.HipHeight + root.Size.Y * 0.5
			local base = pos - Vector3.new(0, lift, 0)
			local tip = base + dir * dist
			visDraw(visGet(e, 1, 0.6 * SIXBOX, 0.25 * SIXBOX), base, tip)
			local side = dir:Cross(Vector3.new(0, 1, 0))
			visDraw(visGet(e, 2, 0.2, 0.2), tip - side * 2, tip + side * 2)
			visDraw(visGet(e, 3, 0.2, 0.2), tip - dir * 2, tip + dir * 2)
		elseif e.Kind == "c00lkidd" then
			local remain = e.Duration
			local dir = look * Vector3.new(1, 0, 1)
			if loopT then
				if not e.DashStart then e.DashStart = os.clock() - math.min(loopT.TimePosition, e.Duration) end
				remain = math.max(0, e.Duration - (os.clock() - e.DashStart))
				local v = pivot.AssemblyLinearVelocity * Vector3.new(1, 0, 1)
				if v.Magnitude > 1 then dir = v.Unit end
			elseif e.DashStart or mainT.TimePosition > e.Windup + 0.25 then
				for _, v in pairs(e.Visuals) do
					visClear(v)
				end
				return
			end
			if remain <= 0 then
				for _, v in pairs(e.Visuals) do
					visClear(v)
				end
				return
			end
			local diru = if dir.Magnitude < 0.001 then Vector3.new(0, 0, -1) else dir.Unit
			local tip = pos + diru * math.min(CAP, e.Speed * remain)
			local hit = workspace:Raycast(pos, tip - pos, e.Raycast)
			visDraw(visGet(e, 1, 4, 4), pos, if hit then hit.Position else tip)
		else
			local dir = look * Vector3.new(1, 0, 1)
			dir = if dir.Magnitude < 0.001 then Vector3.new(0, 0, -1) else dir.Unit
			if e._spikeDrawn and e._lastSpikePos and e._lastSpikeDir
				and (pos - e._lastSpikePos).Magnitude < 0.08
				and dir:Dot(e._lastSpikeDir) > 0.9995 then
				return
			end
			e._spikeDrawn = true
			e._lastSpikePos = pos
			e._lastSpikeDir = dir
			for i = 1, e.Count do
				local c = pos + dir * (e.Spacing * i)
				local g = workspace:Raycast(c + Vector3.new(0, 12, 0), Vector3.new(0, -80, 0), e.Raycast)
				c = if g then Vector3.new(c.X, g.Position.Y + e.Size.Y / 2, c.Z) else c - Vector3.new(0, hum.HipHeight + root.Size.Y / 2 - e.Size.Y / 2, 0)
				visDraw(visGet(e, i, e.Size.X, e.Size.Y), c - dir * e.Size.Z / 2, c + dir * e.Size.Z / 2)
			end
		end
	end

	-- fn14 TO: Assets.<...> walk + require ModuleScript
	local assetsRoot = nil
	local function assetPath(parts)
		if not assetsRoot then
			assetsRoot = game:GetService("ReplicatedStorage"):FindFirstChild("Assets")
		end
		if not assetsRoot then return nil end
		local cur = assetsRoot
		for _, nm in ipairs(parts) do
			cur = cur:FindFirstChild(nm)
			if not cur then return nil end
		end
		if cur:IsA("ModuleScript") then
			local ok, res = pcall(require, cur)
			if ok and type(res) == "table" then return res end
		end
		return nil
	end

	-- fn15 TO: gom anim (Instance/string/number/table) -> set id
	local function animIds(v, out)
		out = out or {}
		if typeof(v) == "Instance" and v:IsA("Animation") then
			v = v.AnimationId
		end
		if type(v) == "string" or type(v) == "number" then
			local m = tostring(v):match("%d+")
			if m then out[m] = true end
		elseif type(v) == "table" then
			animIds(v.AnimationId or v.Id or v.ID, out)
			for _, x in ipairs(v) do
				animIds(x, out)
			end
		end
		return out
	end

	-- fn16 TO: AABB cua template (BasePart/Model) theo pivot -> (size, center-offset)
	local function templateBox(inst)
		if typeof(inst) ~= "Instance" then return nil end
		if not inst:IsA("BasePart") and not inst:IsA("Model") then return nil end
		local pivot = inst:GetPivot()
		local parts = inst:IsA("BasePart") and { inst } or inst:GetDescendants()
		local mn, mx
		for _, d in ipairs(parts) do
			if d:IsA("BasePart") then
				local rel = pivot:ToObjectSpace(d.CFrame)
				local half = d.Size * 0.5
				for sx = -1, 1, 2 do
					for sy = -1, 1, 2 do
						for sz = -1, 1, 2 do
							local corner = rel:PointToWorldSpace(Vector3.new(half.X * sx, half.Y * sy, half.Z * sz))
							if mn == nil then
								mn, mx = corner, corner
							else
								mn = Vector3.new(math.min(mn.X, corner.X), math.min(mn.Y, corner.Y), math.min(mn.Z, corner.Z))
								mx = Vector3.new(math.max(mx.X, corner.X), math.max(mx.Y, corner.Y), math.max(mx.Z, corner.Z))
							end
						end
					end
				end
			end
		end
		if mn then return mx - mn, (mx + mn) * 0.5 end
		return nil
	end

	-- fn23/25 TO: dung entry theo killer (Config + Skin override, fallback id default TO)
	local function buildEntry(mdl, name, skin)
		local t = GENERIC[name]
		if not t and not NAMED[name] then return nil end
		local side = (name == "Chance") and "Survivors" or "Killers"
		local cfg = assetPath({ side, name, "Config" })
		if not cfg then return nil end
		local scfg = nil
		if skin ~= "" then
			scfg = assetPath({ "Skins", side, name, skin, "Config" })
		end
		local e = { Name = name, Skin = skin, Abilities = {} }
		local function idsOf(key, defId)
			local out = animIds(scfg and scfg.Animations and scfg.Animations[key])
			if not next(out) then out = animIds(cfg.Animations and cfg.Animations[key]) end
			if not next(out) and defId then out[defId] = true end
			return out
		end
		local function numOf(key, def)
			local v = scfg and scfg[key]
			if v == nil then v = cfg[key] end
			if v == nil then return def end
			return v
		end
		if name == "Nosferatu" then
			local function spireNum(key, def)
				local v = scfg and scfg.Spire and scfg.Spire[key]
				if v == nil then v = cfg.Spire and cfg.Spire[key] end
				return type(v) == "number" and math.max(0, v) or def
			end
			e.Cat = {
				CacheKey = name .. ":" .. skin,
				StartIds = idsOf("SpireStart", "72186169160926"),
				LoopIds = idsOf("SpireLoop", "103995840833619"),
				EndIds = idsOf("SpireEnd", "88612618621871"),
				Windup = spireNum("Windup", 0.75),
				Duration = spireNum("Duration", 1.25),
				Radius = spireNum("ExplosionRadius", 17.5),
				Visuals = {},
				DrawAcc = V8DT,
			}
		end
		do
			local kind = (name == "JoshDoe") and "JohnDoe" or name
			if kind == "Chance" or kind == "Sixer" or kind == "JohnDoe" or kind == "c00lkidd" then
				local x = { Kind = kind, Visuals = {}, Accum = V8DT }
				if kind == "Chance" then
					x.Ids = idsOf("AimGun", "133491532453922")
					x.StopIds = {}
					for _, k2 in ipairs({ "GunFire", "GunFail", "GunExplode" }) do
						for id in pairs(idsOf(k2)) do x.StopIds[id] = true end
					end
					x.Width = numOf("ShootHitboxSize", 2.5)
					x.Range = numOf("ShootHitboxRange", 90)
				elseif kind == "Sixer" then
					x.StartIds = idsOf("DemonicPursuitStart", "133363345661032")
					x.Ids = table.clone(x.StartIds)
					for id in pairs(idsOf("DemonicPursuitLoop", "128414736976503")) do x.Ids[id] = true end
					x.StopIds = idsOf("DemonicPursuitLunge", "139309647473555")
					x.Hold = numOf("PursuitHold", NumberRange.new(0.6, 1.25))
					x.BaseSpeed = numOf("PursuitBaseSpeed", 7)
					x.MaxSpeed = numOf("PursuitMaxSpeed", 17)
					x.Speed = numOf("Speed", 9)
					x.Length = numOf("PursuitLength", 0.8)
				elseif kind == "c00lkidd" then
					x.Ids = idsOf("WalkspeedOverrideStart", "98456918873918")
					x.LoopIds = idsOf("WalkspeedOverrideLoop", "106776364623742")
					for id in pairs(x.LoopIds) do x.Ids[id] = true end
					x.StopIds = {}
					for _, k2 in ipairs({ "WalkspeedOverrideHit", "WalkspeedOverrideMiss", "WalkspeedOverrideDuration", "WalkspeedOverrideCollide" }) do
						for id in pairs(idsOf(k2)) do x.StopIds[id] = true end
					end
					x.Speed = numOf("WalkspeedOverrideSpeed", 90)
					x.Duration = numOf("WalkspeedOverrideDuration", 1.34)
					x.Windup = numOf("WalkspeedOverrideWindup", 0.5)
					x.Raycast = RaycastParams.new()
					x.Raycast.FilterType = Enum.RaycastFilterType.Exclude
					x.Raycast.RespectCanCollide = true
				else
					x.Ids = idsOf("CorruptEnergy", "127172483138092")
					x.Size = numOf("SpikeHitboxSize", Vector3.new(11, 5, 5))
					x.Spacing = numOf("DistanceBetweenSpikes", 4)
					x.Count = math.clamp(math.floor(numOf("SpikeAmount", 31)), 0, 64)
					x.Raycast = RaycastParams.new()
					x.Raycast.FilterType = Enum.RaycastFilterType.Exclude
					x.Raycast.RespectCanCollide = true
				end
				if x.Raycast then
					local fl = { folder }
					local plf = workspace:FindFirstChild("Players")
					if plf then table.insert(fl, plf) end
					if visFolder then table.insert(fl, visFolder) end
					if a742pFolder then table.insert(fl, a742pFolder) end
					local cam = workspace.CurrentCamera
					if cam then table.insert(fl, cam) end
					x.Raycast.FilterDescendantsInstances = fl
				end
				e.Extra = x
			end
		end
		for k, ab in pairs(t or {}) do
			local animKey = ab.AnimKey or k
			local ids = animIds(scfg and scfg.Animations and scfg.Animations[animKey])
			if not next(ids) then ids = animIds(cfg.Animations and cfg.Animations[animKey]) end
			if not next(ids) then ids[ab.Animation] = true end
			local tmpl = scfg and scfg.Instances and scfg.Instances[ab.TemplateKey] or cfg.Instances and cfg.Instances[ab.TemplateKey]
			local sz, ctr = templateBox(tmpl)
			local spd = ab.SpeedKey and (scfg and scfg[ab.SpeedKey] or cfg[ab.SpeedKey]) or ab.Speed
			local life = ab.LifetimeKey and (scfg and scfg[ab.LifetimeKey] or cfg[ab.LifetimeKey]) or ab.Lifetime
			local wnp = ab.WindupKey and (scfg and scfg[ab.WindupKey] or cfg[ab.WindupKey]) or ab.Windup
			local dist = ab.DisplayDistance
			if not dist and type(spd) == "number" and type(life) == "number" then dist = spd * life end
			if type(dist) == "number" then
				e.Abilities[k] = {
					Ids = ids,
					Width = sz and math.max(0.05, sz.X) or 0.8,
					Height = sz and math.max(0.05, sz.Y) or 0.8,
					Center = ctr or Vector3.zero,
					Windup = wnp,
					Distance = math.clamp(dist, 0, CAP),
				}
			end
		end
		return e
	end

	-- fn24 TO: xoa entry khoi model
	local function dropEntry(mdl)
		local e = reg[mdl]
		if not e then return end
		for _, ab in pairs(e.Abilities) do
			visDestroy(ab)
		end
		if e.Cat then catDestroy(e.Cat) end
		if e.Extra then extraDestroy(e.Extra) end
		reg[mdl] = nil
	end

	-- fn26 TO: validate + discover (0.15s)
	local function rescan()
		local plf = workspace:FindFirstChild("Players")
		local killersF = plf and plf:FindFirstChild("Killers")
		local survF = plf and plf:FindFirstChild("Survivors")
		for mdl, e in pairs(reg) do
			local nm = mdl:GetAttribute("CharacterName") or mdl.Name
			local sk = mdl:GetAttribute("SkinName") or ""
			if not mdl.Parent or (mdl.Parent ~= killersF and mdl.Parent ~= survF) or nm ~= e.Name or sk ~= e.Skin then
				dropEntry(mdl)
			end
		end
		newFolder()
		for _, f2 in ipairs({ killersF, survF }) do
			if f2 then
				for _, child in ipairs(f2:GetChildren()) do
					if child:IsA("Model") and not reg[child] then
						local nm = child:GetAttribute("CharacterName") or child.Name
						local sk = child:GetAttribute("SkinName") or ""
						local e = buildEntry(child, nm, sk)
						reg[child] = e or { Name = nm, Skin = sk, Unsupported = true, Abilities = {} }
					end
				end
			end
		end
		local n = 0
		for _, e in pairs(reg) do
			if not e.Unsupported then n += 1 end
		end
		W.dbg = { t = os.clock(), n = n, f = folder and folder.Parent ~= nil or false }
	end

	local function stepModel(mdl, e, dt)
		if e.Unsupported then return end
		local hum = (e._hum and e._hum.Parent == mdl) and e._hum or mdl:FindFirstChildOfClass("Humanoid")
		local root = (e._root and e._root.Parent == mdl) and e._root or mdl:FindFirstChild("HumanoidRootPart")
		local anim = (e._anim and e._anim.Parent == hum) and e._anim or (hum and hum:FindFirstChildOfClass("Animator"))
		e._hum, e._root, e._anim = hum, root, anim
		if root and root:IsA("BasePart") then
			local myCh = localPlayer and localPlayer.Character
			local myHrp = myCh and myCh:FindFirstChild("HumanoidRootPart")
			if myHrp and (root.Position - myHrp.Position).Magnitude > 160 then
				if e.Cat then catClear(e.Cat) end
				if e.Extra then extraClear(e.Extra) end
				for _, ab in pairs(e.Abilities) do
					if not ab._cleared then
						ab._cleared = true
						ab._activeTrack = nil
						visClear(ab)
					end
				end
				return
			end
		end
		local alive = mdl.Parent ~= nil and mdl:IsDescendantOf(workspace) and hum ~= nil and hum.Health > 0
		local nowW = os.clock()
		local sampledNow = false
		if anim and (not e._tracks or nowW - (e._tracksAt or 0) >= 0.08) then
			e._tracks = anim:GetPlayingAnimationTracks()
			e._tracksAt = nowW
			sampledNow = true
		elseif not anim then
			if e._tracks ~= nil then
				e._tracks = nil
				sampledNow = true
			end
		end
		local tracks = e._tracks or {}
		if e.Cat then catStep(e.Cat, mdl, root, hum, tracks, dt, sampledNow) end
		if e.Extra then extraStep(e.Extra, mdl, root, hum, tracks, dt, sampledNow) end
		if next(e.Abilities) ~= nil then
			if sampledNow or not e._genTracksCached then
				for _, ab in pairs(e.Abilities) do
					ab._activeTrack = nil
				end
				for _, tr in ipairs(tracks) do
					local id = getWindupTrackId(tr)
					if id and tr.IsPlaying then
						for _, ab in pairs(e.Abilities) do
							if ab.Ids[id] then
								ab._activeTrack = tr
							end
						end
					end
				end
				e._genTracksCached = true
			end
			e._genAcc = (e._genAcc or V8DT) + dt
			local genDrawNow = false
			if e._genAcc >= V8DT then
				e._genAcc = 0
				genDrawNow = true
			end
			for _, ab in pairs(e.Abilities) do
				local tr = ab._activeTrack
				if alive and root and root:IsA("BasePart") and anim and tr and tr.IsPlaying and tr.TimePosition < ab.Windup then
					if ab._cleared or genDrawNow then
						ab._cleared = false
						local off = Vector3.new(ab.Center.X, ab.Center.Y, 0)
						local c = root.CFrame:PointToWorldSpace(CHEST + off)
						visDraw(ab, c, c + root.CFrame.LookVector * ab.Distance)
					end
				elseif not ab._cleared then
					ab._cleared = true
					ab._activeTrack = nil
					visClear(ab)
				end
			end
		end
	end

	local function step(dt)
		acc += dt
		if acc >= SCAN then
			acc = 0
			pcall(rescan)
		end
		for mdl, e in pairs(reg) do
			if not e.Unsupported then
				pcall(stepModel, mdl, e, dt)
			end
		end
	end

	local function clearWindupState()
		if hbConn then
			pcall(function() hbConn:Disconnect() end)
			hbConn = nil
		end
		for mdl in pairs(reg) do
			dropEntry(mdl)
		end
		if folder then
			pcall(function() folder:Destroy() end)
			folder = nil
		end
	end

	function W.set(v)
		W.on = v and true or false
		clearWindupState()
		if W.on then
			newFolder()
			acc = SCAN
			hbConn = rs.Heartbeat:Connect(function(dt)
				if _G.__CS_KILLED or not csAlive then
					pcall(function() W.shutdown() end)
					return
				end
				if not W.on then return end
				pcall(step, dt)
			end)
		end
	end

	function W.shutdown()
		W.on = false
		clearWindupState()
	end

	W.dbg = { t = 0, n = 0, f = false }
	end)
	if not r24ok then Host.mute("[CS-WINDUP] boot fail: ", r24err) end
end

local genCore = {
	esp = false, espGen = 0,
	conns = {}, hl = {}, tags2 = {},
	bars = setmetatable({}, { __mode = "k" }),
	colr = setmetatable({}, { __mode = "k" }),
	prog = setmetatable({}, { __mode = "k" }),
	core = setmetatable({}, { __mode = "k" }),
	pos = setmetatable({}, { __mode = "k" }),
	cachedGens = nil,
	dirty = true,
	cap = 6,
}
local function genIsFake(name)
	return name == "FakeGenerator" or string.match(name, "^FakeGenerator%d+$") ~= nil
end
local function genIsGen(name)
	return name == "Generator" or string.match(name, "^Generator%d+$") ~= nil or genIsFake(name)
end
local function genResolveCore(child)
	local cached = genCore.core[child]
	if cached and cached.Parent and (cached == child or cached:IsDescendantOf(child)) then
		return cached
	end
	local ins = child:FindFirstChild("Instances")
	if ins then
		local m = ins:FindFirstChild("Generator")
		if m and m:IsA("Model") then
			genCore.core[child] = m
			return m
		end
	end
	genCore.core[child] = child
	return child
end
local function genPosOf(child)
	local cachedPos = genCore.pos[child]
	if cachedPos then return cachedPos end
	local okP, pv = pcall(function() return genResolveCore(child):GetPivot().Position end)
	if okP and typeof(pv) == "Vector3" then
		genCore.pos[child] = pv
		return pv
	end
	return nil
end
local function genProgressOf(child)
	if genIsFake(child.Name) then return 0 end
	local pr = genCore.prog[child]
	if pr == nil or (pr ~= false and not (pr.Parent and pr:IsDescendantOf(child))) then
		pr = child:FindFirstChild("Progress") or false
		genCore.prog[child] = pr
	end
	if pr then
		local okv, vv = pcall(function() return pr.Value end)
		if okv and type(vv) == "number" then
			if vv >= 100 then genCore.bars[child] = nil end
			return vv
		end
	end
	local bar = genCore.bars[child]
	if bar == false then return 0 end
	if bar ~= nil and not (bar.Parent and bar:IsDescendantOf(child)) then
		bar = nil
		genCore.bars[child] = nil
	end
	if not bar then
		local best, bestScale = nil, -1
		for _, d in ipairs(child:GetDescendants()) do
			if d:IsA("Frame") and d.Name == "Bar" then
				local okv2, sv = pcall(function() return d.Size.X.Scale end)
				if okv2 and type(sv) == "number" and sv > bestScale then
					best, bestScale = d, sv
				end
			end
		end
		if best then
			genCore.bars[child] = best
			bar = best
		else
			genCore.bars[child] = false
			return 0
		end
	end
	if bar then
		local okv3, sv3 = pcall(function() return bar.Size.X.Scale end)
		if okv3 and type(sv3) == "number" then return sv3 * 100 end
	end
	return 0
end
function genCore.findMaps()
	local found = {}
	local function harvest(container)
		if not container then return end
		local direct = {}
		for _, c in ipairs(container:GetChildren()) do
			if genIsGen(c.Name) then table.insert(direct, c) end
		end
		if #direct > 0 then
			table.insert(found, { container = container, gens = direct })
			return
		end
		local gfolder = container:FindFirstChild("Generators")
		if gfolder then
			local gg = {}
			for _, c in ipairs(gfolder:GetChildren()) do
				if genIsGen(c.Name) then table.insert(gg, c) end
			end
			if #gg > 0 then table.insert(found, { container = gfolder, gens = gg }) end
		end
	end
	local map = workspace:FindFirstChild("Map")
	if map then
		harvest(map)
		local ing = map:FindFirstChild("Ingame") or map:FindFirstChild("ingame")
		harvest(ing)
		if ing then harvest(ing:FindFirstChild("Map")) end
	end
	for _, nm in ipairs({ "ingame", "Ingame", "Game" }) do
		local alt = workspace:FindFirstChild(nm)
		if alt then
			harvest(alt)
			if nm ~= "Game" then harvest(alt:FindFirstChild("Map")) end
		end
	end
	return found
end

local function genDone(inst)
	return genProgressOf(inst) >= 100
end
function genCore.clearAll()
	for _, h in pairs(genCore.hl) do pcall(function() h:Destroy() end) end
	genCore.hl = {}
	for _, d in pairs(genCore.tags2) do pcall(function() d:Remove() end) end
	genCore.tags2 = {}
	table.clear(genCore.bars)
	table.clear(genCore.colr)
	table.clear(genCore.prog)
	table.clear(genCore.core)
	table.clear(genCore.pos)
	genCore.cachedGens = nil
	genCore.dirty = true
end
function genCore.espApply()
	if genCore.dirty or not genCore.cachedGens then
		local list = {}
		local seen = {}
		for _, entry in ipairs(genCore.findMaps()) do
			for _, child in ipairs(entry.gens) do
				if not seen[child] then
					seen[child] = true
					list[#list + 1] = child
				end
			end
		end
		genCore.cachedGens = list
		genCore.dirty = (#list == 0)
	end
	local alive = {}
	local doneCache = {}
	local function isChildDone(inst)
		local v = doneCache[inst]
		if v == nil then
			v = genDone(inst)
			doneCache[inst] = v
		end
		return v
	end
	local refPos = nil
	pcall(function()
		local ch = localPlayer.Character
		local root = ch and ch:FindFirstChild("HumanoidRootPart")
		refPos = (root and root.Position) or (workspace.CurrentCamera and workspace.CurrentCamera.CFrame.Position)
	end)
	local cachedList = genCore.cachedGens or {}
	local validCount = 0
	for _, child in ipairs(cachedList) do
		if child and child.Parent and child:IsDescendantOf(workspace) then
			validCount += 1
			if genCore.esp and not isChildDone(child) then
				alive[#alive + 1] = child
			end
		end
	end
	if #cachedList > 0 and validCount == 0 then
		genCore.dirty = true
	end
	if refPos and #alive > (genCore.cap or 6) then
		local dMap = {}
		for _, g2 in ipairs(alive) do
			local gPos = genPosOf(g2)
			dMap[g2] = gPos and (gPos - refPos).Magnitude or math.huge
		end
		table.sort(alive, function(a2, b2)
			return (dMap[a2] or math.huge) < (dMap[b2] or math.huge)
		end)
	end
	local limit = genCore.cap or 6
	for i2, child in ipairs(alive) do
		local h = genCore.hl[child]
		if i2 <= limit then
			local coreM = genResolveCore(child)
			if h and not h.Parent then
				h = nil
				genCore.hl[child] = nil
			end
			local genFillT = _G.__CS_ESP_T and _G.__CS_ESP_T(0.65) or 0.65
			local genOutT = _G.__CS_ESP_T and _G.__CS_ESP_T(0.3) or 0.3
			if not h and not coreM:FindFirstChild("CSGenHL") then
				h = Instance.new("Highlight")
				h.Name = "CSGenHL"
				h.Adornee = coreM
				h.FillTransparency = genFillT
				h.OutlineTransparency = genOutT
				h.Parent = coreM
				genCore.hl[child] = h
				genCore.colr[child] = nil
			elseif h then
				if math.abs(h.FillTransparency - genFillT) > 0.01 then h.FillTransparency = genFillT end
				if math.abs(h.OutlineTransparency - genOutT) > 0.01 then h.OutlineTransparency = genOutT end
			end
			if h then
				local band = "y"
				if genIsFake(child.Name) then
					band = "o"
				elseif isChildDone(child) then
					band = "g"
				end
				if genCore.colr[child] ~= band then
					genCore.colr[child] = band
					local c = (band == "g" and Color3.fromRGB(0, 255, 0)) or (band == "o" and Color3.fromRGB(255, 165, 0)) or Color3.fromRGB(255, 255, 0)
					pcall(function() h.FillColor = c h.OutlineColor = c end)
				end
			end
		elseif h then
			genCore.hl[child] = nil
			genCore.colr[child] = nil
			pcall(function() h:Destroy() end)
		end
	end
	for child, h in pairs(genCore.hl) do
		if not (child.Parent and child:IsDescendantOf(workspace)) or isChildDone(child) then
			genCore.hl[child] = nil
			genCore.colr[child] = nil
			genCore.bars[child] = nil
			pcall(function() h:Destroy() end)
		end
	end
	for child, bar in pairs(genCore.bars) do
		if not (child and child.Parent and child:IsDescendantOf(workspace)) or (bar ~= false and not (bar.Parent and bar:IsDescendantOf(child))) or isChildDone(child) then
			genCore.bars[child] = nil
			genCore.colr[child] = nil
		end
	end
end
function genCore.espStart()
	genCore.espStop()
	genCore.esp = true
	genCore.dirty = true
	genCore.espApply()
	local function markGenDirtyAndApply(delaySec)
		genCore.dirty = true
		task.delay(delaySec or 1.0, function()
			if genCore.esp and csAlive and not _G.__CS_KILLED then
				genCore.dirty = true
				pcall(genCore.espApply)
			end
		end)
	end
	local function hookGenIngame(ing)
		if not ing then return end
		table.insert(genCore.conns, ing.ChildAdded:Connect(function(c)
			if c.Name == "Map" or c.Name == "Generators" or genIsGen(c.Name) then
				markGenDirtyAndApply(0.8)
			end
		end))
		table.insert(genCore.conns, ing.ChildRemoved:Connect(function(c)
			if c.Name == "Map" or c.Name == "Generators" or genIsGen(c.Name) then
				genCore.dirty = true
			end
		end))
	end
	local function hookGenMap(map)
		if not map then return end
		local ing0 = map:FindFirstChild("Ingame") or map:FindFirstChild("ingame")
		if ing0 then hookGenIngame(ing0) end
		table.insert(genCore.conns, map.ChildAdded:Connect(function(c)
			if c.Name == "Ingame" or c.Name == "ingame" then
				hookGenIngame(c)
				markGenDirtyAndApply(1.0)
			elseif c.Name == "Generators" or genIsGen(c.Name) then
				markGenDirtyAndApply(0.5)
			end
		end))
	end
	local map0 = workspace:FindFirstChild("Map")
	if map0 then hookGenMap(map0) end
	table.insert(genCore.conns, workspace.ChildAdded:Connect(function(c)
		if c.Name == "Map" then
			task.defer(hookGenMap, c)
			markGenDirtyAndApply(1.0)
		elseif c.Name == "Ingame" or c.Name == "ingame" or c.Name == "Game" then
			markGenDirtyAndApply(1.0)
		end
	end))
	genCore.espGen = (genCore.espGen or 0) + 1
	local myGen = genCore.espGen
	task.spawn(function()
		while genCore.esp and genCore.espGen == myGen and csAlive and not _G.__CS_KILLED do
			task.wait(1)
			if genCore.esp and genCore.espGen == myGen then
				pcall(function() genCore.espApply() end)
			end
		end
	end)
end
function genCore.espStop()
	genCore.esp = false
	genCore.espGen = (genCore.espGen or 0) + 1
	for _, c in ipairs(genCore.conns) do pcall(function() c:Disconnect() end) end
	genCore.conns = {}
	genCore.clearAll()
end
-- UI.
do
	local espTab = Host.Tabs.ESP
	local objBox = espTab:AddRightGroupbox("Objects & Traps", "boxes")
	local mapBox = espTab:AddRightGroupbox("Map Objectives", "map")
	local projBox = espTab:AddRightGroupbox("Projectiles & Windups", "crosshair")

	---Run a method on a global engine table safely.
	local function engine(name, method, ...)
		local target = rawget(_G, name)
		if target and target[method] then
			pcall(target[method], ...)
		end
	end

	local function addToggle(box, id, text, name, method, tooltip)
		return box:AddToggle(id, {
			Text = text,
			Tooltip = tooltip,
			Default = false,
			Callback = function(value)
				engine(name, method, value)
			end,
		})
	end

	local master = addToggle(objBox, "esp_objMaster", "Objects ESP", "CS_OBJ", "setMaster")
	objBox:AddDropdown("esp_objTypes", {
		Text = "Object & Trap Types",
		Values = { "Graffiti", "Taph Traps", "Rituals", "Builderman", "Azure Traps" },
		Default = { "Graffiti", "Taph Traps", "Rituals", "Builderman", "Azure Traps" },
		Multi = true,
		Callback = function(selected)
			engine("CS_OBJ", "setTypes", selected)
		end,
	})
	local azure = addToggle(objBox, "esp_objAzure", "Azure Attack Radius", "CS_OBJ", "setAzure")
	local items = addToggle(objBox, "esp_objItems", "Items ESP", "CS_OBJ", "setItems")
	addToggle(objBox, "esp_objTags", "Object name tags", "CS_OBJ", "setTags")

	local function picker(toggle, id, title, default, key)
		pcall(function()
			toggle:AddColorPicker(id, {
				Title = title,
				Default = default,
				Callback = function(color)
					engine("CS_OBJ", "setColor", key, color)
				end,
			})
		end)
	end
	picker(master, "esp_graffitiColor", "Graffiti color", Color3.fromRGB(255, 192, 203), "Graffiti")
	picker(master, "esp_taphColor", "Taph color", Color3.fromRGB(255, 165, 0), "TaphTrap")
	picker(azure, "esp_azureColor", "Azure color", Color3.fromRGB(255, 30, 30), "AzureTrap")
	picker(items, "esp_itemsColor", "Items color", Color3.fromRGB(89, 0, 255), "Items")

	mapBox:AddToggle("esp_generator", {
		Text = "Generator ESP",
		Default = false,
		Callback = function(value)
			if value then
				genCore.espStart()
			else
				genCore.espStop()
			end
		end,
	})
	mapBox:AddToggle("esp_gear", {
		Text = "Gear ESP",
		Default = false,
		Callback = function(value)
			if Host.setGearEsp then
				Host.setGearEsp(value)
			end
		end,
	})
	addToggle(mapBox, "esp_mapItems", "Map Items ESP", "CS_ITEM_MAP", "setMaster")
	addToggle(mapBox, "esp_mapGraffiti", "Brandon: Graffiti & Spray Bottle", "CS_ITEM_MAP", "setGraffiti")
	addToggle(mapBox, "esp_mapFruits", "Hotel: Fruits", "CS_ITEM_MAP", "setFruits")
	addToggle(mapBox, "esp_mapCandy", "Halloween: Candy (Survivor)", "CS_ITEM_MAP", "setCandy")
	addToggle(mapBox, "esp_mapPumpkin", "Halloween: Pumpkin (Killer)", "CS_ITEM_MAP", "setPumpkin")
	addToggle(mapBox, "esp_mapDist", "Show Distance Tags", "CS_ITEM_MAP", "setShowDist")

	local proj = addToggle(projBox, "esp_projectiles", "Projectile Trajectory", "CS_PROJ", "set")
	pcall(function()
		proj:AddColorPicker("esp_projColor", {
			Title = "Marker color",
			Default = Color3.fromRGB(255, 60, 60),
			Callback = function(color)
				engine("CS_PROJ", "setColor", color)
			end,
		})
	end)
	addToggle(projBox, "esp_windup", "Windup Preview", "CS_WINDUP", "set")
end

table.insert(Host.cleanup, function()
	csAlive = false
	pcall(genCore.espStop)

	for _, name in ipairs({ "CS_OBJ", "CS_ITEM_MAP", "CS_PROJ", "CS_WINDUP" }) do
		local target = rawget(_G, name)
		if target and target.shutdown then
			pcall(target.shutdown)
		end
	end
end)

end

-- Module: twoTime.
local function twoTimeModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")
local workspaceService = game:GetService("Workspace")
local statsService = game:GetService("Stats")

-- Constants.
local BACKSTAB_ANIMS = { ["100725497418533"] = true, ["106086955212611"] = true }
local DASHSTAB_ANIMS = { ["89448354637442"] = true, ["107640065977686"] = true }

-- State.
local localPlayer = playersService.LocalPlayer
local alive = true
local connections = {}
local running = false
local config = {
	enabled = false,
	dashstab = false,
	startDelay = 0.05,
	duration = 0.2,
	behindStuds = 4,
	dsStartDelay = 0.1,
	distCheck = false,
	distStuds = 7,
	autoStuds = false,
	standStuds = 5.5,
	runStuds = 3.4,
	detectPing = false,
	moreDirect = false,
}
local flags = { active = false, directStart = false, directEnd = false }
local autoState = { model = nil, pos = nil, speed = 0 }
local replication
local hooked = nil

---Keep a connection so it is disconnected on unload.
local function track(connection)
	table.insert(connections, connection)
	return connection
end

---Return the first living killer model.
local function getKiller()
	local players = workspaceService:FindFirstChild("Players")
	local folder = players and players:FindFirstChild("Killers")
	if not folder then
		return nil
	end

	for _, inst in ipairs(folder:GetDescendants()) do
		if inst:IsA("Model") then
			local humanoid = inst:FindFirstChildOfClass("Humanoid")
			if humanoid and humanoid.Health > 0 and inst:FindFirstChild("HumanoidRootPart") then
				return inst
			end
		end
	end

	return nil
end

---Current network ping in milliseconds.
local function getPing()
	local ok, value = pcall(function()
		return statsService.Network.ServerStatsItem["Data Ping"]:GetValue()
	end)
	if ok and value then
		return value
	end

	local okPing, ping = pcall(function()
		return localPlayer:GetNetworkPing() * 1000
	end)
	return okPing and ping or 20
end

---Whether the killer is inside the configured distance.
local function withinRange(character, killer)
	if not config.distCheck then
		return true
	end

	local root = character:FindFirstChild("HumanoidRootPart")
	local killerRoot = killer:FindFirstChild("HumanoidRootPart")
	return root ~= nil and killerRoot ~= nil and (root.Position - killerRoot.Position).Magnitude <= config.distStuds
end

---Hold the backstab position for the configured duration.
---@param startDelay number
---@param isActive function
local function runSequence(startDelay, isActive)
	if running then
		return
	end
	running = true

	local character = localPlayer.Character
	task.wait(startDelay)

	local root = character and character:FindFirstChild("HumanoidRootPart")
	local multipliers = character and character:FindFirstChild("SpeedMultipliers")
	local sprint = multipliers and multipliers:FindFirstChild("Sprinting")
	if not (character and character.Parent and root and sprint) then
		running = false
		return
	end

	local marker = Instance.new("Part")
	marker.Name = "place"
	marker.Size = Vector3.new(2, 2, 2)
	marker.CanCollide = false
	marker.Anchored = true
	marker.Parent = character

	local primary = character.PrimaryPart
	local oldSpeed = sprint.Value

	if config.moreDirect then
		flags.directStart = true
		task.wait(0.01)
		flags.directStart = false
	end

	local started = os.clock()
	while os.clock() - started < config.duration do
		if not alive or not character.Parent or not marker.Parent or not isActive() then
			break
		end

		sprint.Value = 0
		flags.active = true
		runService.PreRender:Wait()
	end

	if marker.Parent then
		marker:Destroy()
	end
	if character.Parent then
		character.PrimaryPart = primary
	end

	sprint.Value = oldSpeed
	flags.active = false

	if config.moreDirect then
		flags.directStart = true
		task.wait(0.01)
		flags.directEnd = true
		flags.directStart = false
		task.wait(0.01)
		flags.directEnd = false
	end

	running = false
end

-- Replace the replicated position while a sequence is running.
do
	local ok, network = pcall(function()
		setthreadidentity(2)
		local module = require(replicatedStorage:WaitForChild("Modules"):WaitForChild("Network"):WaitForChild("Network"))
		replication = require(replicatedStorage:WaitForChild("Systems"):WaitForChild("Player")
			:WaitForChild("Game"):WaitForChild("CharacterReplication"))
		setthreadidentity(8)
		return module
	end)
	pcall(setthreadidentity, 8)

	if ok and network and replication then
		local original
		original = hookfunction(network.FireServerConnection, function(self, connectionName, eventType, ...)
			if not alive or connectionName ~= "UpdateCharacterPosition" then
				return original(self, connectionName, eventType, ...)
			end

			local args = { ... }
			local character = localPlayer.Character
			local root = character and character:FindFirstChild("HumanoidRootPart")
			local killer = getKiller()
			local killerRoot = killer and killer:FindFirstChild("HumanoidRootPart")

			if root and killerRoot then
				local velocity = root.AssemblyLinearVelocity
				if flags.directStart then
					args[1] = replication.Serialize(root.CFrame * CFrame.new(0, -90000, 0), velocity)
				elseif flags.directEnd then
					args[1] = replication.Serialize(root.CFrame, velocity)
				elseif flags.active then
					args[1] = replication.Serialize(killerRoot.CFrame * CFrame.new(0, 0, config.behindStuds), velocity)
				end
			end

			return original(self, connectionName, eventType, unpack(args))
		end)
		hooked = network.FireServerConnection
	end
end

---Watch the local character animations for the stab cues.
---@param character Model
local function hookCharacter(character)
	local humanoid = character:WaitForChild("Humanoid", 10)
	local animator = humanoid and (humanoid:FindFirstChildOfClass("Animator") or humanoid:WaitForChild("Animator", 5))
	if not animator then
		return
	end

	track(animator.AnimationPlayed:Connect(function(animTrack)
		if not alive or not animTrack.Animation then
			return
		end

		local killer = getKiller()
		if not killer then
			return
		end

		local id = tostring(animTrack.Animation.AnimationId):gsub("%D", "")
		if BACKSTAB_ANIMS[id] and config.enabled then
			if withinRange(character, killer) then
				task.spawn(runSequence, config.startDelay, function()
					return config.enabled
				end)
			end
		elseif DASHSTAB_ANIMS[id] and config.dashstab then
			if withinRange(character, killer) then
				task.spawn(runSequence, config.dsStartDelay, function()
					return config.dashstab
				end)
			end
		end
	end))
end

if localPlayer.Character then
	task.spawn(hookCharacter, localPlayer.Character)
end
track(localPlayer.CharacterAdded:Connect(function(character)
	task.spawn(hookCharacter, character)
end))

-- Auto studs from the killer speed and the ping.
track(runService.Heartbeat:Connect(function(delta)
	if not config.autoStuds then
		autoState.model, autoState.speed = nil, 0
		return
	end

	local killer = getKiller()
	local killerRoot = killer and killer:FindFirstChild("HumanoidRootPart")
	if not killerRoot then
		autoState.model, autoState.speed = nil, 0
		return
	end

	local position = killerRoot.Position
	local raw = 0
	if autoState.model == killer and autoState.pos then
		local flat = Vector3.new(position.X - autoState.pos.X, 0, position.Z - autoState.pos.Z)
		raw = flat.Magnitude / math.max(delta, 0.001)
	end
	autoState.model, autoState.pos = killer, position

	autoState.speed = autoState.speed + (raw - autoState.speed) * math.min(delta * 15, 1)
	local speed = math.clamp(autoState.speed, 0, 30)

	local atRun = config.runStuds
	if config.detectPing then
		atRun = math.max(config.runStuds - ((math.max(getPing(), 20) - 20) / 100) * 1.5, 1)
	end

	local slope = (config.standStuds - atRun) / 26
	config.behindStuds = config.standStuds - speed * slope
end))

-- UI.
do
	local survTab = Host.Tabs.Survivors
	local tabbox = survTab:AddLeftTabbox("Two Time")
	local stab = tabbox:AddTab("Backstab")
	local dash = tabbox:AddTab("Dashstab")

	stab:AddToggle("tt_enabled", {
		Text = "Auto Backstab",
		Default = false,
		Callback = function(value)
			config.enabled = value
		end,
	})
	stab:AddSlider("tt_startDelay", {
		Text = "Start Delay",
		Min = 0, Max = 0.3, Default = config.startDelay, Rounding = 3, Suffix = " s",
		Callback = function(value)
			config.startDelay = value
		end,
	})
	stab:AddSlider("tt_duration", {
		Text = "Duration",
		Min = 0.05, Max = 0.6, Default = config.duration, Rounding = 2, Suffix = " s",
		Callback = function(value)
			config.duration = value
		end,
	})
	stab:AddSlider("tt_behind", {
		Text = "Behind Studs",
		Min = 1, Max = 10, Default = config.behindStuds, Rounding = 1,
		Callback = function(value)
			if not config.autoStuds then
				config.behindStuds = value
			end
		end,
	})
	stab:AddToggle("tt_autoStuds", {
		Text = "Auto Studs",
		Tooltip = "Adjusts Behind Studs from the killer speed.",
		Default = false,
		Callback = function(value)
			config.autoStuds = value
		end,
	})
	stab:AddSlider("tt_standStuds", {
		Text = "Studs When Standing",
		Min = 1, Max = 10, Default = config.standStuds, Rounding = 1,
		Callback = function(value)
			config.standStuds = value
		end,
	})
	stab:AddSlider("tt_runStuds", {
		Text = "Studs When Running",
		Min = 1, Max = 10, Default = config.runStuds, Rounding = 1,
		Callback = function(value)
			config.runStuds = value
		end,
	})
	stab:AddToggle("tt_detectPing", {
		Text = "Also Detect Ping",
		Default = false,
		Callback = function(value)
			config.detectPing = value
		end,
	})
	stab:AddToggle("tt_distCheck", {
		Text = "Distance Check",
		Default = false,
		Callback = function(value)
			config.distCheck = value
		end,
	})
	stab:AddSlider("tt_distStuds", {
		Text = "Stud Distance",
		Min = 2, Max = 30, Default = config.distStuds, Rounding = 1,
		Callback = function(value)
			config.distStuds = value
		end,
	})
	stab:AddToggle("tt_moreDirect", {
		Text = "More Direct",
		Default = false,
		Callback = function(value)
			config.moreDirect = value
		end,
	})

	dash:AddToggle("tt_dashstab", {
		Text = "Dashstab",
		Default = false,
		Callback = function(value)
			config.dashstab = value
		end,
	})
	dash:AddSlider("tt_dsDelay", {
		Text = "Dashstab Start Delay",
		Min = 0, Max = 0.4, Default = config.dsStartDelay, Rounding = 3, Suffix = " s",
		Callback = function(value)
			config.dsStartDelay = value
		end,
	})

	Host.survPanels = Host.survPanels or {}
	Host.survPanels["Two Time"] = { tabbox = tabbox, first = stab }
	if Host.survRefresh then
		Host.survRefresh()
	end
end

table.insert(Host.cleanup, function()
	alive = false
	config.enabled, config.dashstab, config.autoStuds = false, false, false
	flags.active, flags.directStart, flags.directEnd = false, false, false

	if hooked then
		pcall(restorefunction, hooked)
	end

	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end
end)

end

-- Module: more.
local function moreModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")
local workspaceService = game:GetService("Workspace")

-- Constants.
local STAFF_GROUP_ID = 33548380

-- State.
local localPlayer = playersService.LocalPlayer
local alive = true
local connections = {}
local config = {
	staffRoles = {},
	staffLeave = false,
	fov = 70,
	fovOn = false,
}

---Keep a connection so it is disconnected on unload.
local function track(connection)
	table.insert(connections, connection)
	return connection
end

-- Staff detector.
local staffConnection = nil

local function checkStaff(player)
	local ok, role = pcall(function()
		return player:GetRoleInGroup(STAFF_GROUP_ID)
	end)

	if alive and config.staffLeave and ok and config.staffRoles[role] then
		localPlayer:Kick("Staff Detected: " .. player.Name .. " | Role: " .. role)
	end
end

local function setStaffLeave(value)
	config.staffLeave = value

	if staffConnection then
		staffConnection:Disconnect()
		staffConnection = nil
	end

	if not value then
		return
	end

	for _, player in ipairs(playersService:GetPlayers()) do
		if player ~= localPlayer then
			task.spawn(checkStaff, player)
		end
	end

	staffConnection = playersService.PlayerAdded:Connect(function(player)
		task.wait(0.5)
		checkStaff(player)
	end)
end

-- FOV changer.
local defaultFov = nil

track(runService.RenderStepped:Connect(function()
	local camera = workspaceService.CurrentCamera
	if not camera then
		return
	end

	if config.fovOn then
		defaultFov = defaultFov or camera.FieldOfView
		camera.FieldOfView = config.fov
	elseif defaultFov then
		camera.FieldOfView = defaultFov
		defaultFov = nil
	end
end))

-- UI.
do
	local staffBox = Host.Tabs.Anti:AddRightGroupbox("Staff Detector", "shield-alert")
	staffBox:AddDropdown("m_staffRoles", {
		Text = "Staff",
		Tooltip = "Choose roles to detect",
		Values = {
			"Forsaken Developer",
			"Forsaken Head Moderator",
			"Forsaken Moderator",
			"Forsaken Contributor",
			"Forsaken Tester",
			"Member",
		},
		Default = {},
		Multi = true,
		Callback = function(value)
			config.staffRoles = value or {}
		end,
	})
	staffBox:AddToggle("m_staffLeave", {
		Text = "Leave if staff detected",
		Default = false,
		Callback = setStaffLeave,
	})

	local fovBox = Host.Tabs.Player:AddRightGroupbox("FOV Changer", "scan-eye")
	fovBox:AddToggle("m_fovOn", {
		Text = "FOV Changer",
		Default = false,
		Callback = function(value)
			config.fovOn = value
		end,
	})
	fovBox:AddSlider("m_fov", {
		Text = "Field of View",
		Min = 30, Max = 120, Default = 70, Rounding = 0,
		Callback = function(value)
			config.fov = value
		end,
	})

	local creditsBox = Host.Tabs.Credits:AddLeftGroupbox("Credits", "heart")
	for _, line in ipairs({
		"Nerg",
		"Luizzsnx",
		"Mursufan (by his/her sources)",
		"Claude",
		"TURNsaken Devs",
		"selozarfuckyoualone67",
	}) do
		creditsBox:AddLabel(line)
	end
end

table.insert(Host.cleanup, function()
	alive = false
	config.fovOn = false
	setStaffLeave(false)

	local camera = workspaceService.CurrentCamera
	if camera and defaultFov then
		camera.FieldOfView = defaultFov
	end

	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end
end)

end

-- Module: elliot.
local function elliotModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local replicatedStorage = game:GetService("ReplicatedStorage")
local userInputService = game:GetService("UserInputService")
local soundService = game:GetService("SoundService")
local workspaceService = game:GetService("Workspace")

-- Constants.
local AIM_ANIMATION_ID = "114155003741146"
local RUSH_IMAGE = "rbxassetid://128250550180598"
local RUSH_SOUND = "rbxassetid://84766394210518"
local BOOST_SPEED = 33.4
local BUTTON_SIZE = 68

-- State.
local localPlayer = playersService.LocalPlayer
local alive = true
local connections = {}
local rush = {
	enabled = false,
	cooldown = 6,
	onCooldown = false,
	frame = nil,
	gui = nil,
	module = nil,
	defaultSpeed = 22,
}
local aim = {
	enabled = false,
	prediction = 5,
	frontOffset = 2,
	moveThreshold = 16,
	mode = "HRP Aimbot",
	humanoid = nil,
	root = nil,
	autoRotate = nil,
	connection = nil,
}

pcall(function()
	setthreadidentity(2)
	rush.module = require(replicatedStorage.Systems.Character.Game.Sprinting)
	rush.defaultSpeed = rush.module.SprintSpeed
	setthreadidentity(8)
end)
pcall(setthreadidentity, 8)

---Keep a connection so it is disconnected on unload.
local function track(connection)
	table.insert(connections, connection)
	return connection
end

---Set the Elliot sprint FOV multiplier when it exists.
local function setSprintFov(value)
	pcall(function()
		workspaceService.Players.Survivors.Elliot.FOVMultipliers.Sprinting.Value = value
	end)
end

-- Infinite Rush Hour button.
local function activateRush(button, label, overlay)
	if rush.onCooldown then
		return
	end

	local character = localPlayer.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	if not humanoid then
		return
	end

	local sound = Instance.new("Sound")
	sound.SoundId = RUSH_SOUND
	sound.Volume = 0.7
	sound.Parent = soundService
	sound:Play()
	sound.Ended:Connect(function()
		sound:Destroy()
	end)

	rush.onCooldown = true
	local started = tick()
	overlay.Visible = true
	label.Text = tostring(rush.cooldown)
	button.ImageTransparency = 0.5

	if rush.module then
		rush.module.SprintSpeed = BOOST_SPEED
	end
	setSprintFov(1.35)

	local connection
	connection = runService.RenderStepped:Connect(function()
		local elapsed = tick() - started
		if alive and elapsed < rush.cooldown then
			label.Text = tostring(math.ceil(rush.cooldown - elapsed))
			return
		end

		if rush.module then
			rush.module.SprintSpeed = rush.defaultSpeed
		end
		setSprintFov(1)

		label.Text = ""
		overlay.Visible = false
		button.ImageTransparency = 0
		rush.onCooldown = false
		connection:Disconnect()

		-- Reset the movement state so the speed change applies at once.
		task.spawn(function()
			if humanoid and humanoid.Parent then
				humanoid:ChangeState(Enum.HumanoidStateType.RunningNoPhysics)
				task.wait()
				humanoid:ChangeState(Enum.HumanoidStateType.Running)
			end
		end)
	end)
end

local function createRushUi()
	if rush.frame then
		return
	end

	local parent = localPlayer:WaitForChild("PlayerGui")
	local gui = Instance.new("ScreenGui")
	gui.Name = "RushHourButton"
	gui.ResetOnSpawn = false
	gui.Parent = parent
	rush.gui = gui

	local frame = Instance.new("Frame")
	frame.Size = UDim2.fromOffset(BUTTON_SIZE, BUTTON_SIZE)
	frame.Position = UDim2.new(0.5, 0, 0, -4)
	frame.AnchorPoint = Vector2.new(0.5, 0)
	frame.BackgroundTransparency = 1
	frame.Visible = false
	frame.Parent = gui
	rush.frame = frame

	-- Drag support.
	local dragging, dragInput, dragStart, startPos = false, nil, nil, nil
	track(frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging, dragStart, startPos = true, input.Position, frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end))
	track(frame.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end))
	track(userInputService.InputChanged:Connect(function(input)
		if dragging and input == dragInput then
			local delta = input.Position - dragStart
			frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end))

	local button = Instance.new("ImageButton")
	button.Size = UDim2.fromScale(1, 1)
	button.BackgroundTransparency = 1
	button.Image = RUSH_IMAGE
	button.ZIndex = 2
	button.Parent = frame

	local label = Instance.new("TextLabel")
	label.Size = UDim2.fromScale(1, 1)
	label.BackgroundTransparency = 1
	label.TextColor3 = Color3.new(1, 1, 1)
	label.TextSize = BUTTON_SIZE * 0.35
	label.Font = Enum.Font.GothamBold
	label.Text = ""
	label.ZIndex = 3
	label.Parent = button

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.new(0, 0, 0)
	stroke.Thickness = 2.8
	stroke.Parent = label

	local overlay = Instance.new("ImageLabel")
	overlay.Size = UDim2.fromScale(1, 1)
	overlay.BackgroundTransparency = 1
	overlay.Visible = false
	overlay.ZIndex = 1
	overlay.Parent = button

	track(button.MouseButton1Click:Connect(function()
		activateRush(button, label, overlay)
	end))
end

local function setRush(value)
	rush.enabled = value
	if value then
		createRushUi()
	end
	if rush.frame then
		rush.frame.Visible = value
	end
end

-- Elliot aimbot.
local function setupCharacter(character)
	aim.humanoid = character:WaitForChild("Humanoid", 10)
	aim.root = character:WaitForChild("HumanoidRootPart", 10)
end

if localPlayer.Character then
	task.spawn(setupCharacter, localPlayer.Character)
end
track(localPlayer.CharacterAdded:Connect(setupCharacter))

local function isAimAnimationPlaying()
	if not aim.humanoid then
		return false
	end

	for _, animTrack in ipairs(aim.humanoid:GetPlayingAnimationTracks()) do
		local animation = animTrack.Animation
		if animation and tostring(animation.AnimationId):match("%d+") == AIM_ANIMATION_ID then
			return true
		end
	end

	return false
end

---Return the root of the most hurt survivor.
local function getAimTarget()
	local players = workspaceService:FindFirstChild("Players")
	local folder = players and players:FindFirstChild("Survivors")
	if not folder or not aim.root then
		return nil
	end

	local best, lowest = nil, math.huge
	for _, model in ipairs(folder:GetChildren()) do
		if model ~= localPlayer.Character then
			local humanoid = model:FindFirstChildOfClass("Humanoid")
			local root = model:FindFirstChild("HumanoidRootPart")
			if humanoid and root and humanoid.Health > 0 and humanoid.Health < humanoid.MaxHealth
				and humanoid.Health < lowest then
				best, lowest = root, humanoid.Health
			end
		end
	end

	return best
end

local function restoreAutoRotate()
	if aim.autoRotate ~= nil and aim.humanoid then
		aim.humanoid.AutoRotate = aim.autoRotate
	end
	aim.autoRotate = nil
end

local function aimAt(targetRoot)
	if not (targetRoot and targetRoot.Parent and aim.root and aim.humanoid) then
		return
	end

	local velocity = targetRoot.AssemblyLinearVelocity
	local point = targetRoot.Position + targetRoot.CFrame.LookVector * aim.frontOffset
	if velocity.Magnitude > aim.moveThreshold then
		point += velocity.Unit * aim.prediction
	end

	if aim.autoRotate == nil then
		aim.autoRotate = aim.humanoid.AutoRotate
	end
	aim.humanoid.AutoRotate = false
	aim.root.AssemblyAngularVelocity = Vector3.zero

	local direction = (point - aim.root.Position)
	if direction.Magnitude < 0.05 then
		return
	end
	direction = direction.Unit

	local goal = math.atan2(-direction.X, -direction.Z)
	local cframe = aim.root.CFrame
	local current = select(2, cframe:ToEulerAnglesYXZ())
	aim.root.CFrame = CFrame.new(cframe.Position) * CFrame.Angles(0, current + (goal - current) * 0.3, 0)

	if aim.mode == "Camera Aimbot" then
		local camera = workspaceService.CurrentCamera
		camera.CFrame = CFrame.lookAt(camera.CFrame.Position, point)
	end
end

local function setAim(value)
	aim.enabled = value

	if aim.connection then
		aim.connection:Disconnect()
		aim.connection = nil
	end

	if not value then
		restoreAutoRotate()
		return
	end

	aim.connection = runService.RenderStepped:Connect(function()
		if not aim.enabled or not aim.humanoid or not aim.root then
			return
		end

		if not isAimAnimationPlaying() then
			restoreAutoRotate()
			return
		end

		local target = getAimTarget()
		if target then
			pcall(aimAt, target)
		end
	end)
end

-- UI.
do
	local survTab = Host.Tabs.Survivors
	local tabbox = survTab:AddLeftTabbox("Elliot")
	local panel = tabbox:AddTab("Elliot")

	panel:AddToggle("el_rush", {
		Text = "Infinite Rush Hour",
		Tooltip = "Shows a draggable Rush Hour button.",
		Default = false,
		Callback = setRush,
	})
	panel:AddSlider("el_cooldown", {
		Text = "Rush Hour Cooldown",
		Min = 1, Max = 30, Default = rush.cooldown, Rounding = 1, Suffix = " s",
		Callback = function(value)
			rush.cooldown = value
		end,
	})
	panel:AddToggle("el_aimbot", {
		Text = "Elliot Aimbot",
		Default = false,
		Callback = setAim,
	})
	panel:AddDropdown("el_aimType", {
		Text = "Aimbot Type",
		Values = { "HRP Aimbot", "Camera Aimbot" },
		Default = "HRP Aimbot",
		Multi = false,
		Callback = function(value)
			aim.mode = value
		end,
	})
	panel:AddSlider("el_prediction", {
		Text = "Prediction Studs",
		Min = 0, Max = 20, Default = aim.prediction, Rounding = 1,
		Callback = function(value)
			aim.prediction = value
		end,
	})

	Host.survPanels = Host.survPanels or {}
	Host.survPanels.Elliot = { tabbox = tabbox, first = panel }
	if Host.survRefresh then
		Host.survRefresh()
	end
end

table.insert(Host.cleanup, function()
	alive = false
	setAim(false)
	setRush(false)

	if rush.module then
		rush.module.SprintSpeed = rush.defaultSpeed
	end
	setSprintFov(1)

	if rush.gui then
		rush.gui:Destroy()
	end

	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end
end)

end

-- Module: casino.
local function casinoModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local runService = game:GetService("RunService")
local tweenService = game:GetService("TweenService")
local userInputService = game:GetService("UserInputService")
local soundService = game:GetService("SoundService")
local coreGui = game:GetService("CoreGui")
local debrisService = game:GetService("Debris")

-- Constants.
local CELL = 80
local REEL_COUNT = 3
local REEL_WIDTH = 88
local REEL_GAP = 10
local STRIP_LENGTH = 26
local START_COINS = 1000
local GOLD = Color3.fromRGB(255, 200, 60)
local PINK = Color3.fromRGB(255, 60, 140)
local PANEL_BG = Color3.fromRGB(24, 14, 40)

local SYMBOLS = {
	{ text = "7", color = Color3.fromRGB(235, 40, 50), weight = 1, pay = 50, size = 56 },
	{ text = "BAR", color = Color3.fromRGB(30, 30, 50), weight = 2, pay = 20, size = 30 },
	{ text = "$", color = Color3.fromRGB(30, 160, 70), weight = 3, pay = 10, size = 52 },
	{ text = "*", color = Color3.fromRGB(235, 170, 10), weight = 4, pay = 8, size = 60 },
	{ text = "O", color = Color3.fromRGB(215, 30, 90), weight = 6, pay = 5, size = 50 },
}
local TOTAL_WEIGHT = 0
for _, symbol in ipairs(SYMBOLS) do
	TOTAL_WEIGHT += symbol.weight
end

-- State.
local localPlayer = playersService.LocalPlayer
local alive = true
local connections = {}
local casino = {
	enabled = false,
	coins = START_COINS,
	bet = 50,
	spinning = false,
	volume = 0.6,
	gui = nil,
	panel = nil,
	reels = {},
	lastWin = 0,
	pulling = false,
}
local ui = {}

---Keep a connection so it is disconnected on unload.
local function track(connection)
	table.insert(connections, connection)
	return connection
end

---Play a short sound effect.
---@param id string
---@param volume number
---@param speed number
local function playSound(id, volume, speed)
	if casino.volume <= 0 then
		return
	end

	local sound = Instance.new("Sound")
	sound.SoundId = id
	sound.Volume = volume * casino.volume
	sound.PlaybackSpeed = speed or 1
	sound.Parent = soundService
	sound:Play()
	debrisService:AddItem(sound, 3)
end

local SFX_PING = "rbxasset://sounds/electronicpingshort.wav"
local SFX_SNAP = "rbxasset://sounds/snap.mp3"
local SFX_BASS = "rbxasset://sounds/bass.wav"
local SFX_BUTTON = "rbxasset://sounds/button.wav"
local SFX_LOSE = "rbxasset://sounds/uuhhh.mp3"
local SFX_BOOM = "rbxasset://sounds/impact_explosion_03.mp3"

---Play a rising arpeggio.
---@param speeds table
---@param step number
local function playArpeggio(speeds, step)
	task.spawn(function()
		for _, speed in ipairs(speeds) do
			if not alive then
				return
			end
			playSound(SFX_PING, 0.55, speed)
			task.wait(step)
		end
	end)
end

---Pick a weighted random symbol index.
local function randomSymbol()
	local roll = math.random() * TOTAL_WEIGHT
	for index, symbol in ipairs(SYMBOLS) do
		roll -= symbol.weight
		if roll <= 0 then
			return index
		end
	end
	return #SYMBOLS
end

---Format a number with thousands separators.
local function formatNumber(value)
	local text = tostring(math.floor(value))
	local formatted = text:reverse():gsub("(%d%d%d)", "%1,"):reverse()
	return (formatted:gsub("^,", ""))
end

local function create(className, properties, parent)
	local instance = Instance.new(className)
	for key, value in pairs(properties) do
		instance[key] = value
	end
	instance.Parent = parent
	return instance
end

local function addCorner(parent, radius)
	return create("UICorner", { CornerRadius = UDim.new(0, radius) }, parent)
end

local function addStroke(parent, color, thickness)
	return create("UIStroke", { Color = color, Thickness = thickness, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, parent)
end

local function tween(instance, time, properties, style, direction)
	local info = TweenInfo.new(time, style or Enum.EasingStyle.Quad, direction or Enum.EasingDirection.Out)
	local playing = tweenService:Create(instance, info, properties)
	playing:Play()
	return playing
end

---Build one symbol cell.
local function makeCell(parent, symbolIndex, order)
	local symbol = SYMBOLS[symbolIndex]
	local label = create("TextLabel", {
		Size = UDim2.new(1, 0, 0, CELL),
		Position = UDim2.fromOffset(0, (order - 1) * CELL),
		BackgroundTransparency = 1,
		Text = symbol.text,
		TextColor3 = symbol.color,
		TextSize = symbol.size,
		Font = Enum.Font.GothamBlack,
		ZIndex = 3,
	}, parent)
	create("UIStroke", { Color = Color3.fromRGB(255, 255, 255), Thickness = 2, Transparency = 0.5 }, label)
	return label
end

---Fill a reel strip. The first three cells are the symbols currently shown.
local function buildStrip(reel, finalSymbols)
	reel.strip:ClearAllChildren()

	local sequence = {}
	for index = 1, 3 do
		sequence[index] = reel.shown[index]
	end
	for index = 4, STRIP_LENGTH - 3 do
		sequence[index] = randomSymbol()
	end
	sequence[STRIP_LENGTH - 2] = finalSymbols[1]
	sequence[STRIP_LENGTH - 1] = finalSymbols[2]
	sequence[STRIP_LENGTH] = finalSymbols[3]
	sequence[STRIP_LENGTH + 1] = randomSymbol()

	reel.strip.Size = UDim2.new(1, 0, 0, (STRIP_LENGTH + 1) * CELL)
	reel.strip.Position = UDim2.fromOffset(0, 0)
	reel.cells = {}
	for index, symbolIndex in ipairs(sequence) do
		reel.cells[index] = makeCell(reel.strip, symbolIndex, index)
	end

	reel.shown = { finalSymbols[1], finalSymbols[2], finalSymbols[3] }
end

---Spawn a falling coin.
local function spawnCoin(originX, originY)
	if not casino.gui then
		return
	end

	local size = math.random(14, 24)
	local coin = create("Frame", {
		Size = UDim2.fromOffset(size, size),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromOffset(originX, originY),
		BackgroundColor3 = GOLD,
		ZIndex = 60,
	}, casino.gui)
	addCorner(coin, size)
	addStroke(coin, Color3.fromRGB(170, 110, 10), 2)
	create("TextLabel", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		Text = "$",
		TextColor3 = Color3.fromRGB(150, 95, 5),
		TextSize = size * 0.7,
		Font = Enum.Font.GothamBlack,
		ZIndex = 61,
	}, coin)

	local sideways = math.random(-170, 170)
	local rise = math.random(70, 190)
	local rising = tween(coin, 0.3, {
		Position = UDim2.fromOffset(originX + sideways * 0.5, originY - rise),
		Rotation = math.random(-180, 180),
	}, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

	rising.Completed:Once(function()
		tween(coin, 0.8 + math.random() * 0.4, {
			Position = UDim2.fromOffset(originX + sideways, originY + math.random(220, 420)),
			Rotation = math.random(-360, 360),
			BackgroundTransparency = 1,
		}, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
	end)

	debrisService:AddItem(coin, 1.6)
end

local function coinShower(count)
	local panel = casino.panel
	if not panel then
		return
	end

	local center = panel.AbsolutePosition + panel.AbsoluteSize * Vector2.new(0.45, 0.35)
	task.spawn(function()
		for index = 1, count do
			if not alive then
				return
			end
			spawnCoin(center.X + math.random(-120, 120), center.Y)
			if index % 3 == 0 then
				playSound(SFX_PING, 0.25, 1.6 + math.random() * 0.8)
				task.wait(0.03)
			end
		end
	end)
end

local function shakePanel()
	local panel = casino.panel
	if not panel then
		return
	end

	local base = panel.Position
	task.spawn(function()
		for index = 1, 10 do
			if not alive or not panel.Parent then
				return
			end
			local power = (11 - index) * 1.2
			panel.Position = base + UDim2.fromOffset(math.random(-power, power), math.random(-power, power))
			task.wait(0.03)
		end
		panel.Position = base
	end)
end

local function showBanner(text, color, big)
	local banner = ui.banner
	banner.Text = text
	banner.TextColor3 = color
	banner.Visible = true
	banner.Rotation = big and -8 or 0
	banner.TextTransparency = 0
	banner.Size = UDim2.fromOffset(0, 0)

	local grow = tween(banner, 0.35, { Size = UDim2.fromOffset(300, big and 70 or 54) },
		Enum.EasingStyle.Back, Enum.EasingDirection.Out)
	if big then
		tween(banner, 0.35, { Rotation = 0 }, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
	end

	grow.Completed:Once(function()
		task.delay(big and 1.6 or 1.1, function()
			if banner.Parent then
				local fade = tween(banner, 0.4, { TextTransparency = 1 })
				fade.Completed:Once(function()
					banner.Visible = false
				end)
			end
		end)
	end)
end

local function flashPanel(color)
	local flash = ui.flash
	flash.BackgroundColor3 = color
	flash.BackgroundTransparency = 0.35
	tween(flash, 0.6, { BackgroundTransparency = 1 })
end

---Animate the coin counter to a new value.
local function setCoins(value, animated)
	local from = casino.coins
	casino.coins = value

	if not animated then
		ui.coins.Text = formatNumber(value)
		return
	end

	local holder = Instance.new("NumberValue")
	holder.Value = from
	local connection
	connection = holder.Changed:Connect(function(current)
		ui.coins.Text = formatNumber(current)
	end)

	local playing = tween(holder, 0.8, { Value = value }, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
	playing.Completed:Once(function()
		connection:Disconnect()
		holder:Destroy()
		ui.coins.Text = formatNumber(casino.coins)
	end)
end

local function clampBet()
	local maxBet = math.max(1, casino.coins)
	casino.bet = math.clamp(math.floor(casino.bet), 1, maxBet)
	ui.betBox.Text = tostring(casino.bet)
end

local function refreshRefill()
	ui.refill.Visible = casino.coins < 1 and not casino.spinning
end

---Work out the payout for three symbols.
local function evaluate(result)
	local a, b, c = result[1], result[2], result[3]
	if a == b and b == c then
		return SYMBOLS[a].pay * casino.bet, "triple", a
	end
	if a == b or b == c or a == c then
		return math.floor(casino.bet * 0.5), "pair", nil
	end
	return 0, "none", nil
end

local function finishSpin(result, bet)
	local payout, kind, symbolIndex = evaluate(result)
	casino.lastWin = payout
	ui.win.Text = payout > 0 and ("WIN  " .. formatNumber(payout)) or "WIN  0"

	if kind == "triple" then
		local jackpot = symbolIndex == 1
		local multiplier = SYMBOLS[symbolIndex].pay
		setCoins(casino.coins + payout, true)
		coinShower(math.clamp(14 + multiplier * 2, 16, 70))
		playArpeggio(jackpot and { 1, 1.19, 1.5, 1.78, 2, 2.38 } or { 1, 1.25, 1.5, 2 }, 0.09)
		if jackpot then
			playSound(SFX_BOOM, 0.6, 1.2)
			shakePanel()
			flashPanel(Color3.fromRGB(255, 240, 160))
			showBanner("JACKPOT!", GOLD, true)
		else
			flashPanel(PINK)
			showBanner(multiplier >= 10 and "BIG WIN!" or "WINNER!", multiplier >= 10 and GOLD or Color3.fromRGB(120, 255, 160), multiplier >= 10)
		end
		tween(ui.reelStroke, 0.2, { Thickness = 6 })
		task.delay(1.4, function()
			if ui.reelStroke.Parent then
				tween(ui.reelStroke, 0.4, { Thickness = 3 })
			end
		end)
	elseif kind == "pair" then
		setCoins(casino.coins + payout, true)
		playArpeggio({ 1, 1.33 }, 0.1)
		if payout > 0 then
			coinShower(6)
		end
		showBanner("PAIR  +" .. formatNumber(payout), Color3.fromRGB(150, 210, 255), false)
	else
		playSound(SFX_LOSE, 0.35, 1.5)
		tween(ui.win, 0.1, { TextColor3 = Color3.fromRGB(255, 90, 90) })
		task.delay(0.5, function()
			if ui.win.Parent then
				tween(ui.win, 0.4, { TextColor3 = Color3.fromRGB(255, 225, 150) })
			end
		end)
	end

	casino.spinning = false
	clampBet()
	refreshRefill()
end

local function pullLever()
	if casino.spinning or not casino.enabled then
		return
	end

	clampBet()
	local bet = casino.bet
	if casino.coins < 1 or bet > casino.coins then
		playSound(SFX_BUTTON, 0.5, 0.6)
		return
	end

	casino.spinning = true
	setCoins(casino.coins - bet, true)
	ui.win.Text = "WIN  ..."
	refreshRefill()

	-- Lever pull animation.
	playSound(SFX_SNAP, 0.6, 0.55)
	playSound(SFX_BASS, 0.35, 1.4)
	local pull = tween(ui.stick, 0.18, { Size = UDim2.fromOffset(10, 36) }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
	tween(ui.knob, 0.18, { BackgroundColor3 = Color3.fromRGB(255, 120, 120) })
	pull.Completed:Once(function()
		tween(ui.stick, 0.45, { Size = UDim2.fromOffset(10, 120) }, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
		tween(ui.knob, 0.45, { BackgroundColor3 = Color3.fromRGB(225, 35, 55) })
	end)

	-- Decide the result first, then animate towards it.
	local result = { randomSymbol(), randomSymbol(), randomSymbol() }

	local stopped = 0
	for index, reel in ipairs(casino.reels) do
		local finalSymbols = { randomSymbol(), result[index], randomSymbol() }
		buildStrip(reel, finalSymbols)
		reel.spinning = true
		reel.lastCell = 0
		reel.frame.BackgroundColor3 = Color3.fromRGB(215, 210, 225)

		local target = -(STRIP_LENGTH - 3) * CELL
		local duration = 1.3 + (index - 1) * 0.5
		local move = tween(reel.strip, duration, { Position = UDim2.fromOffset(0, target) },
			Enum.EasingStyle.Quint, Enum.EasingDirection.Out)

		move.Completed:Once(function()
			reel.spinning = false
			reel.frame.BackgroundColor3 = Color3.fromRGB(245, 240, 230)
			playSound(SFX_BUTTON, 0.45, 0.8 + index * 0.15)

			-- Small settle bounce.
			reel.strip.Position = UDim2.fromOffset(0, target + 7)
			tween(reel.strip, 0.18, { Position = UDim2.fromOffset(0, target) }, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out)

			stopped += 1
			if stopped == REEL_COUNT then
				task.delay(0.15, function()
					if alive then
						finishSpin(result, bet)
					end
				end)
			end
		end)
	end
end

local function setBet(value)
	casino.bet = value
	clampBet()
	playSound(SFX_BUTTON, 0.25, 1.4)
end

local function makeButton(parent, text, position, size, color, callback)
	local button = create("TextButton", {
		Size = size,
		Position = position,
		BackgroundColor3 = color,
		Text = text,
		TextColor3 = Color3.new(1, 1, 1),
		TextSize = 15,
		Font = Enum.Font.GothamBold,
		AutoButtonColor = false,
		ZIndex = 5,
	}, parent)
	addCorner(button, 8)
	addStroke(button, Color3.fromRGB(0, 0, 0), 1.5).Transparency = 0.5

	track(button.MouseEnter:Connect(function()
		tween(button, 0.12, { BackgroundColor3 = color:Lerp(Color3.new(1, 1, 1), 0.18) })
	end))
	track(button.MouseLeave:Connect(function()
		tween(button, 0.12, { BackgroundColor3 = color })
	end))
	track(button.MouseButton1Click:Connect(callback))
	return button
end

local function buildGui()
	local parent
	pcall(function()
		parent = (gethui and gethui()) or coreGui
	end)
	parent = parent or localPlayer:WaitForChild("PlayerGui")

	local gui = create("ScreenGui", {
		Name = "LuckySlots",
		ResetOnSpawn = false,
		IgnoreGuiInset = true,
		DisplayOrder = 90,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	}, parent)
	casino.gui = gui

	local panel = create("Frame", {
		Size = UDim2.fromOffset(392, 478),
		AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.new(1, 460, 1, -22),
		BackgroundColor3 = PANEL_BG,
		BorderSizePixel = 0,
		Visible = false,
	}, gui)
	addCorner(panel, 20)
	addStroke(panel, GOLD, 3)
	create("UIGradient", {
		Rotation = 90,
		Color = ColorSequence.new(Color3.fromRGB(58, 22, 78), Color3.fromRGB(18, 10, 32)),
	}, panel)
	casino.panel = panel

	-- Header and drag handle.
	local header = create("TextLabel", {
		Size = UDim2.new(1, 0, 0, 46),
		BackgroundTransparency = 1,
		Text = "LUCKY SLOTS",
		TextColor3 = GOLD,
		TextSize = 26,
		Font = Enum.Font.GothamBlack,
		Active = true,
		ZIndex = 4,
	}, panel)
	create("UIStroke", { Color = Color3.fromRGB(120, 40, 10), Thickness = 2 }, header)

	local dragging, dragInput, dragStart, startPos = false, nil, nil, nil
	track(header.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging, dragStart, startPos = true, input.Position, panel.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end))
	track(header.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end))
	track(userInputService.InputChanged:Connect(function(input)
		if dragging and input == dragInput then
			local delta = input.Position - dragStart
			panel.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end))

	-- Marquee bulbs.
	ui.bulbs = {}
	for index = 1, 17 do
		local bulb = create("Frame", {
			Size = UDim2.fromOffset(8, 8),
			Position = UDim2.new(0, 14 + (index - 1) * 22, 0, 48),
			BackgroundColor3 = GOLD,
			ZIndex = 4,
		}, panel)
		addCorner(bulb, 8)
		ui.bulbs[index] = bulb
	end

	-- Reel window.
	local reelWidth = REEL_COUNT * REEL_WIDTH + (REEL_COUNT - 1) * REEL_GAP
	local window = create("Frame", {
		Size = UDim2.fromOffset(reelWidth + 16, CELL * 3 + 16),
		Position = UDim2.fromOffset(12, 68),
		BackgroundColor3 = Color3.fromRGB(12, 6, 20),
		ZIndex = 2,
	}, panel)
	addCorner(window, 14)
	ui.reelStroke = addStroke(window, PINK, 3)

	for index = 1, REEL_COUNT do
		local frame = create("Frame", {
			Size = UDim2.fromOffset(REEL_WIDTH, CELL * 3),
			Position = UDim2.fromOffset(8 + (index - 1) * (REEL_WIDTH + REEL_GAP), 8),
			BackgroundColor3 = Color3.fromRGB(245, 240, 230),
			ClipsDescendants = true,
			ZIndex = 2,
		}, window)
		addCorner(frame, 8)

		local strip = create("Frame", {
			Size = UDim2.new(1, 0, 0, (STRIP_LENGTH + 1) * CELL),
			BackgroundTransparency = 1,
			ZIndex = 2,
		}, frame)

		-- Cylinder shading.
		local shade = create("Frame", {
			Size = UDim2.fromScale(1, 1),
			BackgroundColor3 = Color3.new(0, 0, 0),
			ZIndex = 6,
		}, frame)
		create("UIGradient", {
			Rotation = 90,
			Transparency = NumberSequence.new({
				NumberSequenceKeypoint.new(0, 0.35),
				NumberSequenceKeypoint.new(0.28, 1),
				NumberSequenceKeypoint.new(0.72, 1),
				NumberSequenceKeypoint.new(1, 0.35),
			}),
		}, shade)
		addCorner(shade, 8)

		local reel = {
			frame = frame,
			strip = strip,
			shown = { randomSymbol(), randomSymbol(), randomSymbol() },
			cells = {},
			spinning = false,
			lastCell = 0,
			lastTick = 0,
		}
		casino.reels[index] = reel
		buildStrip(reel, { reel.shown[1], reel.shown[2], reel.shown[3] })
		strip.Position = UDim2.fromOffset(0, -(STRIP_LENGTH - 3) * CELL)
	end

	-- Payline.
	create("Frame", {
		Size = UDim2.fromOffset(reelWidth + 16, 3),
		Position = UDim2.fromOffset(12, 68 + 8 + CELL * 1.5 - 1),
		BackgroundColor3 = Color3.fromRGB(255, 50, 70),
		BackgroundTransparency = 0.25,
		ZIndex = 8,
	}, panel)
	create("TextLabel", {
		Size = UDim2.fromOffset(14, 20),
		Position = UDim2.fromOffset(-2, 68 + 8 + CELL * 1.5 - 10),
		BackgroundTransparency = 1,
		Text = ">",
		TextColor3 = GOLD,
		TextSize = 22,
		Font = Enum.Font.GothamBlack,
		ZIndex = 9,
	}, panel)

	-- Lever.
	local track_ = create("Frame", {
		Size = UDim2.fromOffset(46, 196),
		Position = UDim2.fromOffset(326, 78),
		BackgroundColor3 = Color3.fromRGB(14, 8, 24),
		ZIndex = 2,
	}, panel)
	addCorner(track_, 23)
	addStroke(track_, GOLD, 2)

	create("Frame", {
		Size = UDim2.fromOffset(30, 30),
		AnchorPoint = Vector2.new(0.5, 1),
		Position = UDim2.new(0.5, 0, 1, -6),
		BackgroundColor3 = Color3.fromRGB(150, 150, 165),
		ZIndex = 3,
	}, track_)
	addCorner(track_:FindFirstChildOfClass("Frame"), 30)

	ui.stick = create("Frame", {
		Size = UDim2.fromOffset(10, 120),
		AnchorPoint = Vector2.new(0.5, 1),
		Position = UDim2.new(0.5, 0, 1, -22),
		BackgroundColor3 = Color3.fromRGB(190, 190, 205),
		ZIndex = 4,
	}, track_)
	addCorner(ui.stick, 5)

	ui.knob = create("TextButton", {
		Size = UDim2.fromOffset(40, 40),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0),
		BackgroundColor3 = Color3.fromRGB(225, 35, 55),
		Text = "",
		AutoButtonColor = false,
		ZIndex = 6,
	}, ui.stick)
	addCorner(ui.knob, 40)
	addStroke(ui.knob, Color3.fromRGB(255, 190, 190), 2)
	create("Frame", {
		Size = UDim2.fromOffset(10, 10),
		Position = UDim2.fromOffset(9, 7),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BackgroundTransparency = 0.35,
		ZIndex = 7,
	}, ui.knob)
	addCorner(ui.knob:FindFirstChildOfClass("Frame"), 10)

	track(ui.knob.MouseButton1Click:Connect(pullLever))
	track(ui.knob.MouseEnter:Connect(function()
		if not casino.spinning then
			tween(ui.knob, 0.15, { Size = UDim2.fromOffset(46, 46) })
		end
	end))
	track(ui.knob.MouseLeave:Connect(function()
		tween(ui.knob, 0.15, { Size = UDim2.fromOffset(40, 40) })
	end))

	create("TextLabel", {
		Size = UDim2.fromOffset(60, 16),
		Position = UDim2.fromOffset(319, 278),
		BackgroundTransparency = 1,
		Text = "PULL",
		TextColor3 = GOLD,
		TextSize = 13,
		Font = Enum.Font.GothamBold,
		ZIndex = 4,
	}, panel)

	-- Coins and win display.
	local coinBox = create("Frame", {
		Size = UDim2.fromOffset(176, 60),
		Position = UDim2.fromOffset(12, 318),
		BackgroundColor3 = Color3.fromRGB(12, 6, 20),
		ZIndex = 3,
	}, panel)
	addCorner(coinBox, 12)
	addStroke(coinBox, GOLD, 2)
	create("TextLabel", {
		Size = UDim2.new(1, 0, 0, 18),
		Position = UDim2.fromOffset(0, 4),
		BackgroundTransparency = 1,
		Text = "COINS",
		TextColor3 = Color3.fromRGB(190, 170, 120),
		TextSize = 12,
		Font = Enum.Font.GothamBold,
		ZIndex = 4,
	}, coinBox)
	ui.coins = create("TextLabel", {
		Size = UDim2.new(1, 0, 0, 34),
		Position = UDim2.fromOffset(0, 20),
		BackgroundTransparency = 1,
		Text = formatNumber(casino.coins),
		TextColor3 = GOLD,
		TextSize = 26,
		Font = Enum.Font.GothamBlack,
		ZIndex = 4,
	}, coinBox)

	local winBox = create("Frame", {
		Size = UDim2.fromOffset(176, 60),
		Position = UDim2.fromOffset(196, 318),
		BackgroundColor3 = Color3.fromRGB(12, 6, 20),
		ZIndex = 3,
	}, panel)
	addCorner(winBox, 12)
	addStroke(winBox, PINK, 2)
	ui.win = create("TextLabel", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		Text = "WIN  0",
		TextColor3 = Color3.fromRGB(255, 225, 150),
		TextSize = 22,
		Font = Enum.Font.GothamBlack,
		ZIndex = 4,
	}, winBox)

	-- Bet controls.
	create("TextLabel", {
		Size = UDim2.fromOffset(40, 36),
		Position = UDim2.fromOffset(12, 392),
		BackgroundTransparency = 1,
		Text = "BET",
		TextColor3 = Color3.fromRGB(190, 170, 120),
		TextSize = 15,
		Font = Enum.Font.GothamBold,
		ZIndex = 4,
	}, panel)
	ui.betBox = create("TextBox", {
		Size = UDim2.fromOffset(112, 36),
		Position = UDim2.fromOffset(52, 392),
		BackgroundColor3 = Color3.fromRGB(12, 6, 20),
		Text = tostring(casino.bet),
		TextColor3 = Color3.new(1, 1, 1),
		TextSize = 18,
		Font = Enum.Font.GothamBold,
		ClearTextOnFocus = false,
		PlaceholderText = "amount",
		ZIndex = 5,
	}, panel)
	addCorner(ui.betBox, 8)
	addStroke(ui.betBox, GOLD, 1.5)

	track(ui.betBox.FocusLost:Connect(function()
		local digits = ui.betBox.Text:gsub("%D", "")
		casino.bet = tonumber(digits) or casino.bet
		clampBet()
	end))

	local buttonColor = Color3.fromRGB(88, 50, 130)
	makeButton(panel, "1/2", UDim2.fromOffset(172, 392), UDim2.fromOffset(60, 36), buttonColor, function()
		setBet(math.max(1, math.floor(casino.bet / 2)))
	end)
	makeButton(panel, "x2", UDim2.fromOffset(238, 392), UDim2.fromOffset(60, 36), buttonColor, function()
		setBet(casino.bet * 2)
	end)
	makeButton(panel, "MAX", UDim2.fromOffset(304, 392), UDim2.fromOffset(76, 36), Color3.fromRGB(190, 50, 100), function()
		setBet(casino.coins)
	end)

	ui.hint = create("TextLabel", {
		Size = UDim2.new(1, -24, 0, 22),
		Position = UDim2.fromOffset(12, 440),
		BackgroundTransparency = 1,
		Text = "Fake coins only. Pull the lever to spin.",
		TextColor3 = Color3.fromRGB(150, 130, 185),
		TextSize = 13,
		Font = Enum.Font.Gotham,
		ZIndex = 4,
	}, panel)

	ui.refill = makeButton(panel, "REFILL COINS", UDim2.fromOffset(12, 436), UDim2.new(1, -24, 0, 32),
		Color3.fromRGB(40, 150, 80), function()
			casino.coins = START_COINS
			setCoins(START_COINS, true)
			playArpeggio({ 1, 1.25, 1.5 }, 0.08)
			casino.bet = 50
			clampBet()
			ui.refill.Visible = false
		end)
	ui.refill.Visible = false
	ui.refill.ZIndex = 10

	-- Banner and flash overlays.
	ui.banner = create("TextLabel", {
		Size = UDim2.fromOffset(300, 54),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromOffset(196, 68 + 8 + CELL * 1.5),
		BackgroundColor3 = Color3.fromRGB(10, 4, 18),
		BackgroundTransparency = 0.15,
		Text = "",
		TextColor3 = GOLD,
		TextSize = 30,
		Font = Enum.Font.GothamBlack,
		Visible = false,
		ZIndex = 30,
	}, panel)
	addCorner(ui.banner, 12)
	addStroke(ui.banner, GOLD, 3)

	ui.flash = create("Frame", {
		Size = UDim2.fromScale(1, 1),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BackgroundTransparency = 1,
		ZIndex = 25,
		Active = false,
	}, panel)
	addCorner(ui.flash, 20)

	clampBet()
	return panel
end

-- Reel tick sounds and marquee lights.
local lightPhase = 0
track(runService.Heartbeat:Connect(function(delta)
	if not casino.panel or not casino.panel.Visible then
		return
	end

	for _, reel in ipairs(casino.reels) do
		if reel.spinning then
			local cellIndex = math.floor(-reel.strip.Position.Y.Offset / CELL)
			if cellIndex ~= reel.lastCell then
				reel.lastCell = cellIndex
				if os.clock() - reel.lastTick > 0.045 then
					reel.lastTick = os.clock()
					playSound(SFX_PING, 0.12, 2.3)
				end
			end
		end
	end

	lightPhase += delta * (casino.spinning and 14 or 4)
	for index, bulb in ipairs(ui.bulbs) do
		local on = (math.floor(lightPhase) + index) % 3 == 0
		bulb.BackgroundColor3 = on and GOLD or Color3.fromRGB(110, 70, 30)
	end
end))

local function setEnabled(value)
	casino.enabled = value

	if value and not casino.panel then
		buildGui()
	end

	local panel = casino.panel
	if not panel then
		return
	end

	if value then
		panel.Visible = true
		tween(panel, 0.55, { Position = UDim2.new(1, -22, 1, -22) }, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
		playSound(SFX_PING, 0.4, 1.3)
	else
		local slide = tween(panel, 0.35, { Position = UDim2.new(1, 460, 1, -22) }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
		slide.Completed:Once(function()
			if not casino.enabled then
				panel.Visible = false
			end
		end)
	end
end

-- UI.
do
	local box = Host.Tabs.Extra:AddLeftGroupbox("Casino", "dices")

	box:AddToggle("ex_gambling", {
		Text = "Gambling",
		Tooltip = "Shows a slot machine with fake coins.",
		Default = false,
		Callback = setEnabled,
	})
	box:AddSlider("ex_gamblingVolume", {
		Text = "SFX Volume",
		Min = 0, Max = 100, Default = 60, Rounding = 0, Suffix = " %",
		Callback = function(value)
			casino.volume = value / 100
		end,
	})
	box:AddButton({
		Text = "Reset Coins",
		Func = function()
			casino.coins = START_COINS
			if ui.coins then
				setCoins(START_COINS, false)
				clampBet()
				refreshRefill()
			end
		end,
	})
end

table.insert(Host.cleanup, function()
	alive = false
	casino.enabled = false

	if casino.gui then
		casino.gui:Destroy()
	end

	for _, connection in ipairs(connections) do
		pcall(function()
			connection:Disconnect()
		end)
	end
end)

end

-- Module: yuki.
local function yukiModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local replicatedStorage = game:GetService("ReplicatedStorage")
local runService = game:GetService("RunService")
local workspaceService = game:GetService("Workspace")

local Library = Host.Lib
local localPlayer = playersService.LocalPlayer

---Read an option value.
local function opt(name, fallback)
	local option = Library.Options[name]
	if option == nil then
		return fallback
	end
	return option.Value
end

---Read a toggle value.
local function tog(name)
	local toggle = Library.Toggles[name]
	return toggle ~= nil and toggle.Value == true
end

-- Shared network access.
local network
local remoteEvent
pcall(function()
	local netFolder = replicatedStorage:WaitForChild("Modules", 10):WaitForChild("Network", 10)
	network = Host.require(netFolder:WaitForChild("Network", 10))
	remoteEvent = netFolder.Network:FindFirstChild("RemoteEvent")
end)

local actorsModule
---Current actor object of the local player.
local function getMyActor()
	if not actorsModule then
		pcall(function()
			actorsModule = Host.require(replicatedStorage.Modules.Gameplay.Actors)
		end)
	end
	local list = actorsModule and actorsModule.CurrentActors
	if type(list) ~= "table" then
		return nil
	end
	local actor = list[localPlayer]
	if type(actor) == "table" then
		return actor
	end
	for _, other in pairs(list) do
		if type(other) == "table" and (other.Player == localPlayer or other.Rig == localPlayer.Character) then
			return other
		end
	end
	return nil
end

-- C00lKidd.
local Ck = { maid = {}, lunge = nil, noclipOriginal = {}, noclipActive = false, direction = nil }
local WSO_FALLBACK_SPEED = 90
local WSO_MAX_DURATION = 1.9

---Convert a world vector to the space the LinearVelocity expects.
local function toConstraintSpace(constraint, vector)
	if constraint.RelativeTo == Enum.ActuatorRelativeTo.Attachment0 and constraint.Attachment0 then
		return constraint.Attachment0.WorldCFrame:VectorToObjectSpace(vector)
	end
	return vector
end

---Stop the lunge and release the character.
local function stopLunge(constraint, rootPart)
	Ck.direction = nil

	if constraint.Parent then
		pcall(function()
			constraint.VectorVelocity = Vector3.zero
			constraint.LineVelocity = 0
			constraint.Enabled = false
		end)
	end

	if rootPart.Parent then
		local velocity = rootPart.AssemblyLinearVelocity
		rootPart.AssemblyLinearVelocity = Vector3.new(0, velocity.Y, 0)
	end
end

---Steer the lunge with the movement input.
local function steerLunge(constraint, character, rootPart, humanoid)
	local look = rootPart.CFrame.LookVector
	Ck.direction = Vector3.new(look.X, 0, look.Z).Unit

	local lineMode = constraint.VelocityConstraintMode == Enum.VelocityConstraintMode.Line
	local initialSpeed = lineMode and constraint.LineVelocity or constraint.VectorVelocity.Magnitude
	local speed = initialSpeed > 0 and initialSpeed or WSO_FALLBACK_SPEED

	local startedAt = os.clock()
	local connection, resultConnection

	local function finish()
		if not connection then
			return
		end
		connection:Disconnect()
		connection = nil
		if resultConnection then
			resultConnection:Disconnect()
		end
		Ck.aimTarget = nil
		stopLunge(constraint, rootPart)
	end

	-- The game creates "Result" in the character when the ability ends.
	resultConnection = character.ChildAdded:Connect(function(child)
		if child.Name == "Result" then
			finish()
		end
	end)

	connection = runService.Heartbeat:Connect(function()
		if not (tog("CKSteer") or tog("CKWsoAim")) or not constraint.Parent or not rootPart.Parent or os.clock() - startedAt > WSO_MAX_DURATION then
			return finish()
		end

		local input = humanoid.MoveDirection
		local flatInput = Vector3.new(input.X, 0, input.Z)
		if tog("CKSteer") and flatInput.Magnitude > 0.1 then
			Ck.direction = flatInput.Unit
		end

		-- WSO Aim overrides the direction while a target exists.
		if tog("CKWsoAim") and Ck.aimDirection then
			local aimed = Ck.aimDirection(rootPart, speed)
			if aimed then
				Ck.direction = aimed
			end
		end

		local direction = Ck.direction
		if not direction then
			return
		end

		-- Keep the speed constant so the collision check does not trigger.
		local velocity = toConstraintSpace(constraint, direction * speed)
		if lineMode then
			constraint.LineDirection = velocity.Unit
			constraint.LineVelocity = speed
		else
			constraint.VectorVelocity = velocity
		end

		local position = rootPart.Position
		rootPart.CFrame = CFrame.lookAt(position, position + direction)
	end)

	table.insert(Ck.maid, connection)
	table.insert(Ck.maid, resultConnection)
end

---Restore the collisions the character had before the ability.
local function restoreCollisions()
	for part, canCollide in pairs(Ck.noclipOriginal) do
		if part.Parent then
			part.CanCollide = canCollide
		end
	end
	Ck.noclipOriginal = {}
	Ck.noclipActive = false
end

---Disable collisions while the lunge constraint exists.
local function noclipLunge(constraint, character)
	Ck.noclipActive = true

	local startedAt = os.clock()
	local steppedConnection, resultConnection

	local function finish()
		if not steppedConnection then
			return
		end
		steppedConnection:Disconnect()
		steppedConnection = nil
		resultConnection:Disconnect()
		restoreCollisions()
	end

	resultConnection = character.ChildAdded:Connect(function(child)
		if child.Name == "Result" then
			finish()
		end
	end)

	steppedConnection = runService.Stepped:Connect(function()
		if not tog("CKNoclip") or not constraint.Parent or not character.Parent or os.clock() - startedAt > WSO_MAX_DURATION then
			return finish()
		end

		for _, part in ipairs(character:GetDescendants()) do
			if part:IsA("BasePart") then
				if Ck.noclipOriginal[part] == nil then
					Ck.noclipOriginal[part] = part.CanCollide
				end
				part.CanCollide = false
			end
		end
	end)

	table.insert(Ck.maid, steppedConnection)
	table.insert(Ck.maid, resultConnection)
end

---Hook a character and wait for the lunge constraint.
local function onCharacterAdded(character)
	local rootPart = character:WaitForChild("HumanoidRootPart", 10)
	local humanoid = character:WaitForChild("Humanoid", 10)
	if not rootPart or not humanoid then
		return
	end

	local function check(child)
		if not (child:IsA("LinearVelocity") and child.Name == "LinearVelocity") then
			return
		end
		if tog("CKSteer") or tog("CKWsoAim") then
			steerLunge(child, character, rootPart, humanoid)
		end
		if tog("CKNoclip") and not Ck.noclipActive then
			noclipLunge(child, character)
		end
	end

	table.insert(Ck.maid, rootPart.ChildAdded:Connect(check))
	for _, child in ipairs(rootPart:GetChildren()) do
		check(child)
	end
end

table.insert(Ck.maid, localPlayer.CharacterAdded:Connect(onCharacterAdded))
if localPlayer.Character then
	task.spawn(onCharacterAdded, localPlayer.Character)
end

-- Anti Crash: drop the collision report so the server never ends the lunge.
local crashName = localPlayer.Name .. "C00lkiddCollision"
local crashId
pcall(function()
	local registry = Host.require(replicatedStorage:WaitForChild("ConnectionRegistry", 10))
	if type(registry) == "table" then
		crashId = registry[crashName]
	end
end)

if typeof(hookmetamethod) == "function" and remoteEvent then
	pcall(function()
		local oldNamecall
		oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
			if not Host.unloaded and rawequal(self, remoteEvent) and getnamecallmethod() == "FireServer"
				and not checkcaller() and tog("CKAntiCrash") then
				local identifier = ...
				if identifier ~= nil and (identifier == crashName or identifier == crashId) then
					return
				end
			end
			return oldNamecall(self, ...)
		end))
	end)
end

-- Panel in the killer selector.
local ckTabbox = Host.Tabs.Killer:AddLeftTabbox("C00lKidd")
local ckTab = ckTabbox:AddTab("Abilities")
ckTab:AddToggle("CKSteer", {
	Text = "Walkspeed Override Control",
	Default = false,
	Tooltip = "Steer the lunge with your movement input.",
})
ckTab:AddToggle("CKAntiCrash", {
	Text = "Anti Crash",
	Default = false,
	Tooltip = "Blocks the collision report so the lunge does not end on walls.",
})
ckTab:AddToggle("CKNoclip", {
	Text = "WSO Noclip",
	Default = false,
	Tooltip = "Removes your collisions while the lunge lasts.",
})
ckTab:AddToggle("CKWsoAim", {
	Text = "WSO Aim",
	Default = false,
	Tooltip = "Homes the lunge on the best survivor with movement prediction.",
})
ckTab:AddSlider("CKWsoAimPred", {
	Text = "WSO Prediction",
	Min = 0,
	Max = 2,
	Default = 1,
	Rounding = 2,
})
ckTab:AddToggle("CKCorruptAim", {
	Text = "Corrupt Nature Aim",
	Default = false,
	Tooltip = "Aims Corrupt Nature at the best survivor with movement prediction.",
})

if Host.killPanels then
	Host.killPanels["C00lKidd"] = { tabbox = ckTabbox, first = ckTab }
	if Host.killRefresh then
		Host.killRefresh()
	end
end

-- Noli: Void Rush tap to start, tap again to stop on touch and gamepad.
local Rush = { backing = nil, proxy = nil, actor = nil, latched = false, pressedAt = 0 }

---Is the Void Rush charging or dashing.
local function rushActive(actor)
	local rig = actor and actor.Rig
	local state = rig and rig:GetAttribute("VoidRushState")
	return state == "Charging" or state == "Dashing"
end

---Is the last input a touch or a gamepad.
local function rushToggleInput()
	local inputType = game:GetService("UserInputService"):GetLastInputType()
	if inputType == Enum.UserInputType.Touch then
		return true
	end
	return inputType.Name:find("Gamepad") ~= nil
end

---Put the original held table back.
local function removeRushProxy()
	local actor = Rush.actor
	if actor and Rush.proxy and actor.HeldAbilities == Rush.proxy then
		local restored = {}
		for key, value in pairs(Rush.backing) do
			restored[key] = value
		end
		actor.HeldAbilities = restored
	end
	Rush.backing, Rush.proxy, Rush.actor, Rush.latched = nil, nil, nil, false
end

---Wrap HeldAbilities so a tap latches the ability and a second tap releases it.
local function installRushProxy(actor)
	local backing = actor.HeldAbilities
	if type(backing) ~= "table" then
		return
	end

	local proxy = setmetatable({}, {
		__index = function(_, key)
			return backing[key]
		end,
		__newindex = function(_, key, value)
			if key ~= "VoidRush" or not rushToggleInput() then
				backing[key] = value
				return
			end

			-- Release is ignored while latched.
			if value == nil or value == false then
				if Rush.latched then
					return
				end
				backing[key] = value
				return
			end

			-- Press: second tap stops it, first tap starts it.
			if Rush.latched then
				Rush.latched = false
				backing[key] = nil
				return
			end
			Rush.latched = true
			Rush.pressedAt = os.clock()
			backing[key] = value
		end,
		__pairs = function()
			return next, backing, nil
		end,
	})

	Rush.backing, Rush.proxy, Rush.actor = backing, proxy, actor
	actor.HeldAbilities = proxy
end

local rushConnection = runService.Heartbeat:Connect(function()
	if Host.unloaded then
		return
	end

	local actor = getMyActor()
	if not actor then
		return
	end
	if Rush.actor ~= actor or actor.HeldAbilities ~= Rush.proxy then
		Rush.proxy = nil
		Rush.latched = false
		installRushProxy(actor)
	end

	-- Drop the latch once the ability ended on its own.
	if Rush.latched and not rushActive(actor) and os.clock() - Rush.pressedAt > 0.8 then
		Rush.latched = false
		if Rush.backing then
			Rush.backing.VoidRush = nil
		end
	end
end)

-- Noli: Nova silent aim, answers the client invoke that asks for the aim position.
local Nova = {
	motion = setmetatable({}, { __mode = "k" }),
	remote = nil,
	origInvoke = nil,
	ping = 0.06,
	pingAt = 0,
	params = RaycastParams.new(),
	cfg = {
		maxRange = 60,
		aimOffset = 0.2,
		windup = 0.7,
		speed = 80,
		iterations = 6,
		velBlend = 0.6,
		moveDirBlend = 0.25,
		walkThreshold = 17.5,
		walkLead = 1.2,
		walkExtra = 0.06,
		walkSmooth = 0.72,
		walkConf = 0.65,
		sprintLead = 1.12,
		sprintExtra = 0.04,
		sprintSmooth = 0.6,
		sprintConf = 0.5,
		accelSmooth = 0.25,
		accelClamp = 95,
		groundAccel = 0.18,
		jukeDot = 0.05,
		confRecovery = 6,
		maxLead = 1.85,
		speedCap = 34,
		headOffset = 2.2,
		directHead = 0.25,
		extraAbove = 0.85,
		maxAbove = 2.6,
		dropBehind = 0.15,
		explosion = 26,
		obstacleRadius = 0.9,
	},
}
Nova.params.FilterType = Enum.RaycastFilterType.Exclude
Nova.params.IgnoreWater = true

---Is the local player Noli.
function Nova.isNoli()
	local character = localPlayer.Character
	if not character then
		return false
	end
	local name = tostring(character:GetAttribute("CharacterName") or character:GetAttribute("ActorName") or character.Name):lower()
	return name:find("noli", 1, true) ~= nil
end

---Windup and projectile speed from the actor config when available.
function Nova.config()
	local actor = getMyActor()
	local config = actor and actor.Config
	local windup = config and tonumber(config.NovaWindup) or Nova.cfg.windup
	local speed = config and tonumber(config.NovaProjectileSpeed) or Nova.cfg.speed
	return windup, speed
end

---Network ping in seconds.
function Nova.getPing()
	local now = os.clock()
	if now - Nova.pingAt >= 0.25 then
		Nova.pingAt = now
		local ok, ms = pcall(function()
			return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
		end)
		if ok and type(ms) == "number" and ms == ms then
			Nova.ping = math.clamp(ms / 1000, 0.03, 0.45)
		end
	end
	return Nova.ping
end

---Walk the survivors folder.
function Nova.eachSurvivor(character, visit)
	local playersFolder = workspaceService:FindFirstChild("Players")
	local folder = playersFolder and playersFolder:FindFirstChild("Survivors")
	if not folder then
		return
	end
	for _, model in ipairs(folder:GetChildren()) do
		if model ~= character and model:IsA("Model") then
			local root = model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart
			local humanoid = model:FindFirstChildOfClass("Humanoid")
			if root and humanoid and humanoid.Health > 0 then
				visit(root, humanoid, model)
			end
		end
	end
end

---Instances the aim rays must ignore.
function Nova.filter(character, targetModel)
	local ignore = {}
	if character then
		table.insert(ignore, character)
	end
	if targetModel then
		table.insert(ignore, targetModel)
	end
	local playersFolder = workspaceService:FindFirstChild("Players")
	local hitboxes = workspaceService:FindFirstChild("Hitboxes")
	if playersFolder then
		table.insert(ignore, playersFolder)
	end
	if hitboxes then
		table.insert(ignore, hitboxes)
	end
	return ignore
end

---Track velocity and acceleration of a survivor.
function Nova.sample(root, humanoid)
	local c = Nova.cfg
	local position, now = root.Position, os.clock()
	local state = humanoid:GetState()
	local airborne = state == Enum.HumanoidStateType.Freefall or state == Enum.HumanoidStateType.Jumping
	local assemblyVelocity = root.AssemblyLinearVelocity
	local data = Nova.motion[root]

	if not data then
		Nova.motion[root] = {
			pos = position, time = now, vel = assemblyVelocity, lastVel = assemblyVelocity,
			accel = Vector3.zero, conf = 1, airborne = airborne, walking = false,
		}
		return
	end

	local delta = now - data.time
	if delta < 0.016 then
		return
	end

	local rawVelocity = ((position - data.pos) / delta):Lerp(assemblyVelocity, 1 - c.velBlend)
	local flatRaw = Vector3.new(rawVelocity.X, 0, rawVelocity.Z)

	local moveDirection = humanoid.MoveDirection
	if moveDirection.Magnitude > 0.1 then
		local desired = math.max(flatRaw.Magnitude, math.min(humanoid.WalkSpeed, c.speedCap))
		local moveVelocity = Vector3.new(moveDirection.X, 0, moveDirection.Z).Unit * desired
		flatRaw = flatRaw:Lerp(moveVelocity, flatRaw.Magnitude < 2 and 0.65 or c.moveDirBlend)
		rawVelocity = Vector3.new(flatRaw.X, rawVelocity.Y, flatRaw.Z)
	end

	if flatRaw.Magnitude > c.speedCap then
		flatRaw = flatRaw.Unit * c.speedCap
		rawVelocity = Vector3.new(flatRaw.X, rawVelocity.Y, flatRaw.Z)
	end

	local walking = flatRaw.Magnitude >= 1.5 and flatRaw.Magnitude <= c.walkThreshold
	local minConf = walking and c.walkConf or c.sprintConf
	local smooth = walking and c.walkSmooth or c.sprintSmooth

	local previous = Vector3.new(data.vel.X, 0, data.vel.Z)
	if previous.Magnitude > 2 and flatRaw.Magnitude > 2 then
		local dot = previous.Unit:Dot(flatRaw.Unit)
		if dot < c.jukeDot then
			data.conf = math.min(data.conf, math.clamp((dot + 1) * 0.5, minConf, 1))
			data.accel = data.accel * 0.3
		else
			data.conf = math.min(1, data.conf + delta * c.confRecovery)
		end
	else
		data.conf = math.min(1, data.conf + delta * c.confRecovery)
	end

	data.vel = data.vel:Lerp(rawVelocity, smooth)
	local rawAccel = (data.vel - data.lastVel) / delta
	if rawAccel.Magnitude > c.accelClamp then
		rawAccel = rawAccel.Unit * c.accelClamp
	end
	local weight = airborne and 0.15 or c.groundAccel
	data.accel = data.accel:Lerp(Vector3.new(rawAccel.X * weight, 0, rawAccel.Z * weight), c.accelSmooth)
	data.lastVel, data.pos, data.time, data.airborne, data.walking = data.vel, position, now, airborne, walking
end

---Predict where the survivor will be after leadTime seconds.
function Nova.predict(root, leadTime)
	local c = Nova.cfg
	local scale = tonumber(opt("NovaAimPred", 1)) or 1
	local data = Nova.motion[root]
	local base = root.Position + Vector3.new(0, c.aimOffset, 0)
	local velocity = data and data.vel or root.AssemblyLinearVelocity
	local accel = data and data.accel or Vector3.zero
	local conf = data and data.conf or 1
	local airborne = data and data.airborne or false
	local flatSpeed = Vector3.new(velocity.X, 0, velocity.Z).Magnitude

	local walking = data and data.walking or (flatSpeed >= 1.5 and flatSpeed <= c.walkThreshold)
	local lead = walking and c.walkLead or c.sprintLead
	local extra = walking and c.walkExtra or c.sprintExtra
	local t = math.clamp((leadTime + extra) * lead * scale, 0, c.maxLead)

	local effective = t * conf
	local hx = velocity.X * effective + 0.5 * accel.X * effective * effective
	local hz = velocity.Z * effective + 0.5 * accel.Z * effective * effective
	local vy = airborne and (velocity.Y * t - 0.5 * workspaceService.Gravity * t * t) or (velocity.Y * effective)
	local predicted = base + Vector3.new(hx, vy, hz)

	local moveVector = predicted - base
	if moveVector.Magnitude > 1 then
		Nova.params.FilterDescendantsInstances = Nova.filter(localPlayer.Character, root.Parent)
		local hit = workspaceService:Raycast(base, moveVector, Nova.params)
		if hit then
			predicted = hit.Position - moveVector.Unit * 1.2
		end
	end
	return predicted
end

---Lift the aim over walls and aim at head height.
function Nova.headAim(spawn, predicted, targetRoot, targetModel, character)
	local c = Nova.cfg
	local head = targetModel and targetModel:FindFirstChild("Head")
	local deltaY = predicted.Y - targetRoot.Position.Y
	local headY
	if head and head:IsA("BasePart") then
		headY = head.Position.Y + deltaY + c.directHead
	else
		headY = predicted.Y + c.headOffset + c.directHead
	end

	local ignore = Nova.filter(character, targetModel)
	Nova.params.FilterDescendantsInstances = ignore

	local toTarget = predicted - spawn
	local distance = toTarget.Magnitude
	if distance < 0.5 then
		return Vector3.new(predicted.X, headY, predicted.Z)
	end

	local wallHit = workspaceService:Spherecast(spawn, c.obstacleRadius, toTarget, Nova.params)
	if not wallHit or not wallHit.Instance then
		return Vector3.new(predicted.X, headY, predicted.Z)
	end

	local wallDistance = (wallHit.Position - spawn).Magnitude
	local proximity = 1 - math.clamp(wallDistance / math.max(distance, 1), 0, 1)
	local lift = c.extraAbove * (0.45 + 0.55 * proximity)
	local targetY = math.clamp(headY + lift, headY, headY + c.maxAbove)

	local ceiling = workspaceService:Raycast(Vector3.new(predicted.X, targetY + 12, predicted.Z), Vector3.new(0, -16, 0), Nova.params)
	if ceiling and ceiling.Position.Y > predicted.Y + 1 then
		targetY = math.min(targetY, ceiling.Position.Y - 0.8)
	end

	local flat = Vector3.new(predicted.X - spawn.X, 0, predicted.Z - spawn.Z)
	if flat.Magnitude < 0.01 then
		return Vector3.new(predicted.X, targetY, predicted.Z)
	end

	local pullBack = math.clamp(c.explosion * c.dropBehind, 0, math.max(distance - wallDistance, 0) * 0.35)
	local xz = predicted - flat.Unit * pullBack
	return Vector3.new(xz.X, targetY, xz.Z)
end

---Solve the aim point with an iterated time of flight.
function Nova.solve(targetRoot, targetModel, character, spawn)
	local windup, speed = Nova.config()
	speed = math.max(speed, 1)
	local baseDelay = windup + Nova.getPing()
	local t = (targetRoot.Position - spawn).Magnitude / speed
	local aim = targetRoot.Position

	for _ = 1, Nova.cfg.iterations do
		local predicted = Nova.predict(targetRoot, t + baseDelay)
		aim = Nova.headAim(spawn, predicted, targetRoot, targetModel, character)
		local newT = (aim - spawn).Magnitude / speed
		if math.abs(newT - t) < 0.008 then
			break
		end
		t = newT
	end
	return aim
end

---Choose the survivor to aim at.
function Nova.pick(character, myRoot)
	local camera = workspaceService.CurrentCamera
	if not camera then
		return nil, nil
	end
	local lookMode = opt("NovaAimMode", "Nearest Survivor") == "Look"
	local center = camera.ViewportSize * 0.5
	local bestRoot, bestModel, bestScore

	Nova.eachSurvivor(character, function(root, _, model)
		local distance = (root.Position - myRoot.Position).Magnitude
		if distance >= Nova.cfg.maxRange then
			return
		end

		local score = distance * 1.15
		if lookMode then
			local screen, onScreen = camera:WorldToViewportPoint(root.Position)
			score = (onScreen and (Vector2.new(screen.X, screen.Y) - center).Magnitude or 10000) + score
		end
		if not bestScore or score < bestScore then
			bestRoot, bestModel, bestScore = root, model, score
		end
	end)
	return bestRoot, bestModel
end

---Answer the aim request, or nil to fall back to the game.
function Nova.answer(request)
	local character = localPlayer.Character
	local myRoot = character and (character:FindFirstChild("HumanoidRootPart") or character.PrimaryPart)
	if not myRoot or not Nova.isNoli() then
		return nil
	end

	local targetRoot, targetModel = Nova.pick(character, myRoot)
	if not targetRoot then
		return nil
	end

	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local hip = humanoid and humanoid.HipHeight or 1.35
	local spawn = myRoot.Position + Vector3.new(0, (hip + myRoot.Size.Y * 0.5) * 0.6, 0)
	local aim = Nova.solve(targetRoot, targetModel, character, spawn)
	if request == "GetMousePosition" then
		return aim
	end

	local camera = workspaceService.CurrentCamera
	return camera and CFrame.lookAt(camera.CFrame.Position, aim) or nil
end

-- C00lKidd: Corrupt Nature aim.
Nova.cn = { windup = 0.28, speed = 58, range = 350 }

---Is the local player C00lKidd.
function Nova.cn.isCk()
	local character = localPlayer.Character
	if not character then
		return false
	end
	local name = tostring(character:GetAttribute("CharacterName") or character.Name):gsub("0", "o"):lower()
	return name:find("coolkid", 1, true) ~= nil
end

---Predict the survivor position after leadTime seconds.
function Nova.cn.predict(root, leadTime)
	local c = Nova.cfg
	local data = Nova.motion[root]
	local base = root.Position + Vector3.new(0, -0.2, 0)
	local velocity = data and data.vel or root.AssemblyLinearVelocity
	local accel = data and data.accel or Vector3.zero
	local conf = data and data.conf or 1
	local airborne = data and data.airborne or false
	local flatSpeed = Vector3.new(velocity.X, 0, velocity.Z).Magnitude

	local walking = data and data.walking or (flatSpeed >= 1.5 and flatSpeed <= c.walkThreshold)
	local lead = walking and 1.22 or 1.12
	local extra = walking and 0.08 or 0.04
	local t = math.clamp((leadTime + extra) * lead, 0, c.maxLead)

	local effective = t * conf
	local hx = velocity.X * effective + 0.5 * accel.X * effective * effective
	local hz = velocity.Z * effective + 0.5 * accel.Z * effective * effective
	local vy = airborne and (velocity.Y * t - 0.5 * workspaceService.Gravity * t * t) or (velocity.Y * effective)
	local predicted = base + Vector3.new(hx, vy, hz)

	Nova.params.FilterDescendantsInstances = { localPlayer.Character, root.Parent }
	local moveVector = predicted - base
	if moveVector.Magnitude > 1 then
		local hit = workspaceService:Raycast(base, moveVector, Nova.params)
		if hit then
			predicted = hit.Position - moveVector.Unit * 1.2
		end
	end

	if predicted.Y < base.Y - 3 then
		local floor = workspaceService:Raycast(base, Vector3.new(0, -60, 0), Nova.params)
		if floor then
			predicted = Vector3.new(predicted.X, math.max(predicted.Y, floor.Position.Y + 2), predicted.Z)
		end
	end
	return predicted
end

---Pick the survivor closest to the crosshair, preferring visible ones.
function Nova.cn.pick(character, myRoot)
	local camera = workspaceService.CurrentCamera
	if not camera then
		return nil
	end
	local center = camera.ViewportSize * 0.5
	local best, bestScore

	Nova.eachSurvivor(character, function(root, _, model)
		local distance = (root.Position - myRoot.Position).Magnitude
		if distance > Nova.cn.range then
			return
		end
		local screen, onScreen = camera:WorldToViewportPoint(root.Position)
		local score = (onScreen and (Vector2.new(screen.X, screen.Y) - center).Magnitude or 10000) + distance * 1.2

		Nova.params.FilterDescendantsInstances = { character }
		local hit = workspaceService:Raycast(camera.CFrame.Position, root.Position - camera.CFrame.Position, Nova.params)
		if hit and not hit.Instance:IsDescendantOf(model) then
			score = score + 5000
		end
		if not bestScore or score < bestScore then
			best, bestScore = root, score
		end
	end)
	return best
end

---Answer the aim request, or nil to fall back to the game.
function Nova.cn.answer(request)
	local character = localPlayer.Character
	local myRoot = character and character:FindFirstChild("HumanoidRootPart")
	if not myRoot or not Nova.cn.isCk() then
		return nil
	end
	local target = Nova.cn.pick(character, myRoot)
	if not target then
		return nil
	end

	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local hip = humanoid and humanoid.HipHeight or 1.35
	local spawn = myRoot.Position + Vector3.new(0, (hip + myRoot.Size.Y * 0.5) * 0.5, 0)
	local speed = Nova.cn.speed
	local baseDelay = Nova.cn.windup + Nova.getPing()
	local t = (target.Position - spawn).Magnitude / speed
	local aim = target.Position
	for _ = 1, Nova.cfg.iterations do
		aim = Nova.cn.predict(target, t + baseDelay)
		local newT = (aim - spawn).Magnitude / speed
		if math.abs(newT - t) < 0.008 then
			break
		end
		t = newT
	end

	if request == "GetMousePosition" then
		return aim
	end
	local camera = workspaceService.CurrentCamera
	return camera and CFrame.lookAt(camera.CFrame.Position, aim) or nil
end

-- C00lKidd: WSO Aim, homing direction for the lunge.
---Pick and keep a survivor for the current lunge.
function Ck.pickAimTarget(rootPart)
	local current = Ck.aimTarget
	if current and current.Parent then
		local humanoid = current.Parent:FindFirstChildOfClass("Humanoid")
		if humanoid and humanoid.Health > 0 then
			return current
		end
	end

	local camera = workspaceService.CurrentCamera
	local center = camera and camera.ViewportSize * 0.5
	local best, bestScore
	Nova.eachSurvivor(localPlayer.Character, function(root)
		local distance = (root.Position - rootPart.Position).Magnitude
		if distance > 200 then
			return
		end
		local score = distance * 1.2
		if camera then
			local screen, onScreen = camera:WorldToViewportPoint(root.Position)
			score = score + (onScreen and (Vector2.new(screen.X, screen.Y) - center).Magnitude or 10000)
		end
		if not bestScore or score < bestScore then
			best, bestScore = root, score
		end
	end)
	Ck.aimTarget = best
	return best
end

---Flat direction toward where the survivor will be when the lunge arrives.
function Ck.aimDirection(rootPart, speed)
	local target = Ck.pickAimTarget(rootPart)
	if not target then
		return nil
	end

	local scale = tonumber(opt("CKWsoAimPred", 1)) or 1
	local data = Nova.motion[target]
	local velocity = data and data.vel or target.AssemblyLinearVelocity
	local accel = data and data.accel or Vector3.zero
	local conf = data and data.conf or 1
	velocity = Vector3.new(velocity.X, 0, velocity.Z)

	local origin = rootPart.Position
	local t = (target.Position - origin).Magnitude / math.max(speed, 1)
	local predicted = target.Position
	for _ = 1, 4 do
		local lead = math.min(t * scale, 1.5) * conf
		predicted = target.Position + velocity * lead + accel * (0.5 * lead * lead)
		t = (predicted - origin).Magnitude / math.max(speed, 1)
	end

	local flat = Vector3.new(predicted.X - origin.X, 0, predicted.Z - origin.Z)
	if flat.Magnitude < 0.5 then
		local direct = Vector3.new(target.Position.X - origin.X, 0, target.Position.Z - origin.Z)
		return direct.Magnitude > 0.1 and direct.Unit or nil
	end
	return flat.Unit
end

---Client invoke handler.
function Nova.invoke(request, ...)
	if not Host.unloaded and (request == "GetMousePosition" or request == "GetCameraCF") then
		if tog("NoliNovaAim") then
			local ok, result = pcall(Nova.answer, request)
			if ok and result ~= nil then
				return result
			end
		end
		if tog("CKCorruptAim") then
			local ok, result = pcall(Nova.cn.answer, request)
			if ok and result ~= nil then
				return result
			end
		end
	end
	if Nova.origInvoke then
		return Nova.origInvoke(request, ...)
	end
end

Nova.heartbeat = runService.Heartbeat:Connect(function()
	if Host.unloaded or not (tog("NoliNovaAim") or tog("CKCorruptAim") or tog("CKWsoAim")) then
		return
	end
	local character = localPlayer.Character
	if character then
		Nova.eachSurvivor(character, Nova.sample)
	end
end)

task.spawn(function()
	local ok, found = pcall(function()
		return replicatedStorage:WaitForChild("Modules", 10)
			:WaitForChild("Network", 10)
			:WaitForChild("Network", 10)
			:WaitForChild("RemoteFunction", 10)
	end)
	if not ok or not found or Host.unloaded then
		return
	end
	Nova.remote = found
	local okCallback, current = pcall(function()
		return typeof(getcallbackvalue) == "function" and getcallbackvalue(found, "OnClientInvoke") or found.OnClientInvoke
	end)
	if okCallback then
		Nova.origInvoke = current
		found.OnClientInvoke = Nova.invoke
	end
end)

-- Noli UI.
local noliTabs = Host.noliTabs
if noliTabs then
	noliTabs.nova:AddToggle("NoliNovaAim", {
		Text = "Nova Silent Aim",
		Default = false,
		Tooltip = "Faces the target during the throw. Only the server sees the turn.",
	})
	noliTabs.nova:AddDropdown("NovaAimMode", {
		Text = "Aim Mode",
		Values = { "Nearest Survivor", "Look" },
		Default = "Nearest Survivor",
		Multi = false,
	})
	noliTabs.nova:AddSlider("NovaAimPred", {
		Text = "Prediction",
		Min = 0,
		Max = 2,
		Default = 1,
		Rounding = 2,
	})
end

-- Cleanup.
table.insert(Host.cleanup, function()
	for _, connection in ipairs(Ck.maid) do
		pcall(function()
			connection:Disconnect()
		end)
	end
	restoreCollisions()
	pcall(function()
		rushConnection:Disconnect()
	end)
	removeRushProxy()
	pcall(function()
		Nova.heartbeat:Disconnect()
	end)
	if Nova.remote and Nova.origInvoke then
		pcall(function()
			Nova.remote.OnClientInvoke = Nova.origInvoke
		end)
	end
end)

end

-- Module: yukiBp.
local function yukiBpModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local replicatedStorage = game:GetService("ReplicatedStorage")
local runService = game:GetService("RunService")
local userInputService = game:GetService("UserInputService")
local workspaceService = game:GetService("Workspace")
local chatService = game:GetService("Chat")
local coreGui = game:GetService("CoreGui")

local Library = Host.Lib
local localPlayer = playersService.LocalPlayer
local env = (typeof(getgenv) == "function" and getgenv()) or _G
local generalTab = Host.Tabs.General

local function opt(name, fallback)
	local o = Library.Options[name]
	if o == nil then
		return fallback
	end
	return o.Value
end

local function tog(name)
	local t = Library.Toggles[name]
	return t ~= nil and t.Value == true
end

-- Infinite Backpack state.
local Bp = { armed = false, stackOn = false, busy = false, lastAttempt = 0, lastTick = 0, owned = {} }
local Gr = { question = "", questionAt = 0 }

-- Network helper shared by the stacker.
local network
local fallbackRemote
pcall(function()
	local netFolder = replicatedStorage:WaitForChild("Modules", 10):WaitForChild("Network", 10)
	local netModule = netFolder:FindFirstChild("Network")
	if netModule then
		network = Host.require(netModule)
	end
	fallbackRemote = netFolder:FindFirstChild("RemoteEvent")
end)

---Fire a game network event.
---@param name string
local function fireServer(name, ...)
	if network and type(network.FireServerConnection) == "function" then
		network:FireServerConnection(name, "REMOTE_EVENT", ...)
	elseif fallbackRemote then
		fallbackRemote:FireServer(name, ...)
	end
end

---Trigger a proximity prompt instantly.
---@param prompt ProximityPrompt
local function triggerPrompt(prompt)
	if not prompt or not prompt.Parent or not prompt.Enabled then
		return
	end
	if typeof(fireproximityprompt) == "function" then
		fireproximityprompt(prompt)
		return
	end
	prompt:InputHoldBegin()
	task.defer(function()
		if prompt and prompt.Parent then
			prompt:InputHoldEnd()
		end
	end)
end

---Return the local survivor context while a match is running.
---@return Model?, BasePart?, Instance?, Instance?
local function getMatchContext()
	local char = localPlayer.Character
	if not char then
		return nil
	end

	local playersFolder = workspaceService:FindFirstChild("Players")
	local survivors = playersFolder and playersFolder:FindFirstChild("Survivors")
	if not survivors or char.Parent ~= survivors then
		return nil
	end

	local mapFolder = workspaceService:FindFirstChild("Map")
	local ingame = mapFolder and mapFolder:FindFirstChild("Ingame")
	local map = ingame and ingame:FindFirstChild("Map")
	if not map then
		return nil
	end

	local humanoid = char:FindFirstChildOfClass("Humanoid")
	local root = char:FindFirstChild("HumanoidRootPart")
	if not humanoid or humanoid.Health <= 0 or not root then
		return nil
	end

	return char, root, ingame, map
end

---Find a ground item matching something already owned.
---@param container Instance
---@param rootPos Vector3
local function findMatchIn(container, rootPos)
	for _, obj in ipairs(container:GetChildren()) do
		if obj:IsA("Tool") then
			local myTool = Bp.owned[obj.Name]
			if myTool then
				local itemRoot = obj:FindFirstChild("ItemRoot") or obj.PrimaryPart
				local prompt = itemRoot and itemRoot:FindFirstChildOfClass("ProximityPrompt")
				if itemRoot and prompt and prompt.Enabled and (itemRoot.Position - rootPos).Magnitude <= 11.5 then
					return myTool, prompt
				end
			end
		end
	end
	return nil
end

---Drop the owned tool and pick both back up so they stack.
---@param existingTool Tool
---@param groundPrompt ProximityPrompt
local function performStack(existingTool, groundPrompt)
	Bp.busy = true
	Bp.lastAttempt = os.clock()

	task.spawn(function()
		local char = getMatchContext()
		if not char or not existingTool or not existingTool.Parent then
			Bp.busy = false
			return
		end

		if existingTool.Parent ~= char then
			fireServer("UpdateItemParent", existingTool)
			local started = os.clock()
			while existingTool.Parent ~= char and (os.clock() - started) < 0.4 do
				runService.Heartbeat:Wait()
			end
		end

		if existingTool.Parent == char then
			fireServer("DropItem", existingTool)
			local droppedPrompt
			local dropStart = os.clock()
			while (os.clock() - dropStart) < 0.5 do
				local parent = existingTool.Parent
				if parent and parent ~= char and parent.Name ~= "Backpack" then
					local itemRoot = existingTool:FindFirstChild("ItemRoot") or existingTool.PrimaryPart
					local prompt = itemRoot and itemRoot:FindFirstChildOfClass("ProximityPrompt")
					if prompt and prompt.Enabled then
						droppedPrompt = prompt
						break
					end
				end
				runService.Heartbeat:Wait()
			end

			if droppedPrompt then
				triggerPrompt(groundPrompt)
				triggerPrompt(droppedPrompt)
			end
		end

		task.wait(0.15)
		Bp.busy = false
	end)
end

-- Draggable STACK button.
local guiParent = (typeof(gethui) == "function" and gethui()) or coreGui
local oldGui = guiParent:FindFirstChild("YukiInfBackpackUI")
if oldGui then
	oldGui:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "YukiInfBackpackUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 50
screenGui.Parent = guiParent

local savedPos = typeof(env.__YUKI_BP_BTN_POS) == "UDim2" and env.__YUKI_BP_BTN_POS or UDim2.new(0.5, -48, 0.22, 0)

local stackButton = Instance.new("TextButton")
stackButton.Size = UDim2.fromOffset(96, 30)
stackButton.Position = savedPos
stackButton.BackgroundColor3 = Color3.fromRGB(16, 16, 20)
stackButton.BackgroundTransparency = 0.25
stackButton.BorderSizePixel = 0
stackButton.AutoButtonColor = false
stackButton.Font = Enum.Font.GothamBlack
stackButton.TextSize = 13
stackButton.Visible = false
stackButton.Parent = screenGui

Instance.new("UICorner", stackButton).CornerRadius = UDim.new(0, 7)
local stackStroke = Instance.new("UIStroke", stackButton)
stackStroke.Color = Color3.fromRGB(45, 45, 55)
stackStroke.Thickness = 1
stackStroke.Transparency = 0.4

---Refresh the button caption and color.
local function refreshStackVisual()
	stackButton.Text = Bp.stackOn and "STACK: ON" or "STACK: OFF"
	stackButton.TextColor3 = Bp.stackOn and Color3.fromRGB(70, 255, 110) or Color3.fromRGB(255, 85, 85)
end
refreshStackVisual()

local activeInput, stateConn, startInputPos, startBtnPos, dragging = nil, nil, nil, nil, false

---Finish the current press and toggle on a plain click.
---@param fireClick boolean
local function endActiveInput(fireClick)
	if not activeInput then
		return
	end
	local wasDrag = dragging
	if stateConn then
		pcall(function()
			stateConn:Disconnect()
		end)
		stateConn = nil
	end
	activeInput, dragging = nil, false
	if fireClick and not wasDrag then
		Bp.stackOn = not Bp.stackOn
		refreshStackVisual()
	end
end

local bpConns = {}

bpConns[1] = stackButton.InputBegan:Connect(function(input)
	if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then
		return
	end
	if activeInput then
		local state = activeInput.UserInputState
		if state ~= Enum.UserInputState.Begin and state ~= Enum.UserInputState.Change then
			endActiveInput(false)
		else
			return
		end
	end
	activeInput = input
	startInputPos = input.Position
	startBtnPos = Vector2.new(stackButton.AbsolutePosition.X, stackButton.AbsolutePosition.Y)
	dragging = false
	stateConn = input.Changed:Connect(function()
		if input ~= activeInput then
			return
		end
		local state = input.UserInputState
		if state == Enum.UserInputState.End then
			endActiveInput(true)
		elseif state == Enum.UserInputState.Cancel then
			endActiveInput(false)
		end
	end)
end)

bpConns[2] = userInputService.InputChanged:Connect(function(input)
	if not activeInput then
		return
	end
	local isTouch = input == activeInput
	local isMouse = activeInput.UserInputType == Enum.UserInputType.MouseButton1
		and input.UserInputType == Enum.UserInputType.MouseMovement
	if not (isTouch or isMouse) then
		return
	end

	local dx, dy = input.Position.X - startInputPos.X, input.Position.Y - startInputPos.Y
	if not dragging and (dx * dx + dy * dy) >= 144 then
		dragging = true
	end
	if dragging then
		local camera = workspaceService.CurrentCamera
		local viewport = camera and camera.ViewportSize or Vector2.new(1280, 720)
		savedPos = UDim2.fromOffset(
			math.clamp(startBtnPos.X + dx, 4, viewport.X - stackButton.AbsoluteSize.X - 4),
			math.clamp(startBtnPos.Y + dy, 4, viewport.Y - stackButton.AbsoluteSize.Y - 4)
		)
		env.__YUKI_BP_BTN_POS = savedPos
		stackButton.Position = savedPos
	end
end)

bpConns[3] = userInputService.InputEnded:Connect(function(input)
	if input == activeInput then
		endActiveInput(true)
	end
end)

bpConns[4] = runService.Heartbeat:Connect(function()
	local now = os.clock()
	if (now - Bp.lastTick) < 0.1 then
		return
	end
	Bp.lastTick = now

	local char, root, ingame, map = getMatchContext()
	local active = Bp.armed and char ~= nil
	if stackButton.Visible ~= active then
		stackButton.Visible = active
	end
	if not active or not Bp.stackOn or Bp.busy or (now - Bp.lastAttempt) < 0.65 then
		return
	end

	table.clear(Bp.owned)
	local hasAny = false
	local backpack = localPlayer:FindFirstChildOfClass("Backpack")
	if backpack then
		for _, item in ipairs(backpack:GetChildren()) do
			if item:IsA("Tool") and item.CanBeDropped then
				Bp.owned[item.Name] = item
				hasAny = true
			end
		end
	end
	for _, item in ipairs(char:GetChildren()) do
		if item:IsA("Tool") and item.CanBeDropped then
			Bp.owned[item.Name] = item
			hasAny = true
		end
	end
	if not hasAny then
		return
	end

	local pos = root.Position
	local myTool, prompt = findMatchIn(ingame, pos)
	if not myTool then
		myTool, prompt = findMatchIn(map, pos)
	end
	if myTool and prompt then
		performStack(myTool, prompt)
	end
end)

-- Auto Ghost Riddles.
local IGNORED = {
	["too slow."] = true, ["too slow"] = true,
	["correct."] = true, ["correct!"] = true,
	["wrong."] = true, ["wrong!"] = true,
	["incorrect."] = true, ["incorrect!"] = true,
	["goodbye."] = true,
}

local RIDDLES = {
	{ { "solace in this realm", "in this realm" }, { noli = true, nosferatu = true, c00lkidd = true, coolkid = true } },
	{ { "willingly without the star", "without the star" }, { noli = true, c00lkidd = true, coolkid = true } },
	{ { "lost their mind", "bloodshed" }, { guest666 = true, sixer = true, stalker = true, c00lkidd = true, coolkid = true } },
	{ { "exploited in the world", "extensively" }, { c00lkidd = true, coolkid = true, itrapped = true, noli = true } },
	{ { "interacted with the admins", "with the admins" }, { itrapped = true, ["1x1x1x1"] = true, johndoe = true } },
	{ { "play alone in their stories", "alone in their stories" }, { nosferatu = true, stalker = true, noli = true } },
	{ { "blade from the heights", "from the heights" }, { ["1x1x1x1"] = true, c00lkidd = true, coolkid = true, itrapped = true } },
	{ { "contempt towards another", "hold a contempt" }, { guest666 = true, sixer = true, azure = true, ["1x1x1x1"] = true } },
	{ { "ill fated end", "ill-fated end" }, { azure = true, johndoe = true, slasher = true } },
	{ { "follow the morning star", "morning star" }, { itrapped = true, azure = true } },
}

---Normalize an answer for lookup.
---@param text string
---@return string
local function normAnswer(text)
	local cleaned = tostring(text or ""):lower():gsub("[^%w]", "")
	return cleaned
end

---Pick the response index that matches the riddle.
---@param answers table
---@param question string
---@return number?
local function findAnswer(answers, question)
	local q = question:lower():gsub("%s+", " ")
	if q == "" then
		return nil
	end

	for _, entry in ipairs(RIDDLES) do
		for _, pattern in ipairs(entry[1]) do
			if q:find(pattern, 1, true) then
				for index = 1, 3 do
					if answers[index] and entry[2][normAnswer(answers[index])] then
						return index
					end
				end
				return nil
			end
		end
	end
	return nil
end

---Click a dialog button through its signals.
---@param button TextButton
local function clickButton(button)
	if typeof(firesignal) == "function" then
		pcall(firesignal, button.Activated)
		pcall(firesignal, button.MouseButton1Click)
		return
	end
	if typeof(getconnections) == "function" then
		for _, signal in ipairs({ button.Activated, button.MouseButton1Click }) do
			for _, connection in ipairs(getconnections(signal)) do
				pcall(function()
					connection:Fire()
				end)
			end
		end
	end
end

---Seconds to wait before answering.
---@return number
local function answerDelay()
	return math.max(tonumber(opt("GRDelay", 2.5)) or 2.5, 0.2)
end

if typeof(hookmetamethod) == "function" and typeof(getnamecallmethod) == "function" then
	pcall(function()
		local originalNamecall
		originalNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
			if not Host.unloaded and self == chatService and getnamecallmethod() == "Chat" and tog("GRAuto") then
				local part, message = ...
				if type(message) == "string" and message ~= "" and part and part.Name ~= "ChatBubble" then
					local clean = message:lower():match("^%s*(.-)%s*$")
					if not IGNORED[clean] then
						Gr.question = message
						Gr.questionAt = os.clock()
					end
				end
			end
			return originalNamecall(self, ...)
		end))
	end)
end

task.spawn(function()
	local playerGui = localPlayer:WaitForChild("PlayerGui", 10)
	if not playerGui or Host.unloaded then
		return
	end

	Gr.conn = playerGui.ChildAdded:Connect(function(gui)
		if Host.unloaded or gui.Name ~= "DialogUIRetroWow" or not tog("GRAuto") then
			return
		end

		task.delay(answerDelay(), function()
			if Host.unloaded or not gui.Parent then
				return
			end

			local background = gui:FindFirstChild("Background")
			local container = background and background:FindFirstChild("TextContainer")
			if not container then
				return
			end

			local buttons, answers = {}, {}
			for index = 1, 3 do
				local button = container:FindFirstChild("Response" .. index)
				if button and button:IsA("TextButton") then
					buttons[index], answers[index] = button, button.Text
				end
			end

			local question = (os.clock() - Gr.questionAt <= 12) and Gr.question or ""
			local pick = findAnswer(answers, question)
			if pick and buttons[pick] then
				clickButton(buttons[pick])
			end
		end)
	end)
end)

-- UI.
local bpBox = generalTab:AddLeftGroupbox("Infinite Backpack", "package")
bpBox:AddToggle("IBArmed", {
	Text = "Infinite Backpack",
	Default = false,
	Tooltip = "Shows a draggable STACK button during a match. Click it to turn stacking on or off.",
	Callback = function(value)
		Bp.armed = value == true
		if not Bp.armed then
			Bp.stackOn = false
			refreshStackVisual()
		end
	end,
})
bpBox:AddLabel("Stacks items by dropping and re-picking them near matching ground items.", true)

local grBox = generalTab:AddRightGroupbox("Auto Ghost Riddles", "skull")
grBox:AddToggle("GRAuto", {
	Text = "Auto Answer Riddles",
	Default = false,
})
grBox:AddSlider("GRDelay", {
	Text = "Answer Delay (s)",
	Min = 0.3,
	Max = 8,
	Default = 2.5,
	Rounding = 1,
})

-- Cleanup.
table.insert(Host.cleanup, function()
	Bp.stackOn = false
	Bp.armed = false
	endActiveInput(false)
	for _, connection in ipairs(bpConns) do
		pcall(function()
			connection:Disconnect()
		end)
	end
	if Gr.conn then
		pcall(function()
			Gr.conn:Disconnect()
		end)
	end
	pcall(function()
		screenGui:Destroy()
	end)
end)

end

-- Module: yukiAb.
local function yukiAbModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local replicatedStorage = game:GetService("ReplicatedStorage")
local collectionService = game:GetService("CollectionService")
local runService = game:GetService("RunService")
local workspaceService = game:GetService("Workspace")
local starterGui = game:GetService("StarterGui")

local Library = Host.Lib
local localPlayer = playersService.LocalPlayer

local function opt(name, fallback)
	local o = Library.Options[name]
	if o == nil then
		return fallback
	end
	return o.Value
end

local function tog(name)
	local t = Library.Toggles[name]
	return t ~= nil and t.Value == true
end

-- Anti Block.
local Ab = { blockIds = {}, conns = {}, watched = setmetatable({}, { __mode = "k" }), hooked = false }
local M1_NAMES = { c00lkidd = "Tag", Noli = "Stab", Sixer = "Carving Slash" }
local assets = replicatedStorage:FindFirstChild("Assets")
local network
local killersFolder, survivorsFolder
local origFire

pcall(function()
	local netFolder = replicatedStorage:WaitForChild("Modules", 10):WaitForChild("Network", 10)
	network = Host.require(netFolder:WaitForChild("Network", 10))
	local playersFolder = workspaceService:WaitForChild("Players", 10)
	killersFolder = playersFolder:WaitForChild("Killers", 10)
	survivorsFolder = playersFolder:WaitForChild("Survivors", 10)
end)

---Collect animation ids out of a config value.
local function addIds(value)
	local kind = type(value)
	if kind == "string" or kind == "number" then
		local id = tostring(value):match("%d+")
		if id then
			Ab.blockIds[id] = true
		end
	elseif kind == "table" then
		for _, entry in pairs(value) do
			addIds(entry)
		end
	end
end

---Read the Guest 1337 block animation ids, base and skins.
local function loadBlockIds()
	local survivorAssets = assets and assets:FindFirstChild("Survivors")
	local base = survivorAssets and survivorAssets:FindFirstChild("Guest1337")
	if base and base:FindFirstChild("Config") then
		local ok, config = pcall(Host.require, base.Config)
		if ok and type(config) == "table" and config.Animations then
			addIds(config.Animations.Block)
		end
	end
	local skinAssets = assets and assets:FindFirstChild("Skins")
	local skins = skinAssets and skinAssets:FindFirstChild("Survivors")
	skins = skins and skins:FindFirstChild("Guest1337")
	if skins then
		for _, skin in ipairs(skins:GetChildren()) do
			local configModule = skin:FindFirstChild("Config")
			if configModule then
				local ok, config = pcall(Host.require, configModule)
				if ok and type(config) == "table" and config.Animations then
					addIds(config.Animations.Block)
				end
			end
		end
	end
end
pcall(loadBlockIds)

---Is this model a Guest 1337.
local function isGuest(model)
	if not (model and model:IsA("Model")) then
		return false
	end
	if model.Name == "Guest1337" then
		return true
	end
	local name = model:GetAttribute("CharacterName") or model:GetAttribute("ActorDisplayName")
	return type(name) == "string" and name:lower():find("guest", 1, true) ~= nil
end

---Is this survivor currently blocking.
local function isBlocking(model)
	if not (model and model.Parent) then
		return false
	end
	if model:GetAttribute("isblocking") == true or model:GetAttribute("Blocking") == true then
		return true
	end
	local resistance = model:FindFirstChild("ResistanceMultipliers")
	local status = resistance and resistance:FindFirstChild("ResistanceStatus")
	if status and status:IsA("ValueBase") and tonumber(status.Value) == 100 then
		return true
	end
	local humanoid = model:FindFirstChildOfClass("Humanoid")
	local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
	if animator then
		for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
			local id = track.Animation and tostring(track.Animation.AnimationId):match("%d+")
			if id and Ab.blockIds[id] and track.IsPlaying then
				return true
			end
		end
	end
	return false
end

---Mirror the block animation into an attribute for a Guest.
local function watchGuest(model)
	if Host.unloaded or Ab.watched[model] or not isGuest(model) then
		return
	end
	Ab.watched[model] = true
	task.spawn(function()
		local humanoid = model:WaitForChild("Humanoid", 5)
		local animator = humanoid and (humanoid:FindFirstChildOfClass("Animator") or humanoid:WaitForChild("Animator", 5))
		if Host.unloaded or not animator then
			return
		end
		table.insert(Ab.conns, animator.AnimationPlayed:Connect(function(track)
			if Host.unloaded then
				return
			end
			local id = track.Animation and tostring(track.Animation.AnimationId):match("%d+")
			if not (id and Ab.blockIds[id]) then
				return
			end
			model:SetAttribute("isblocking", true)
			local done = false
			local function clear()
				if done then
					return
				end
				done = true
				if model.Parent then
					model:SetAttribute("isblocking", false)
				end
			end
			table.insert(Ab.conns, track.Stopped:Once(clear))
			table.insert(Ab.conns, track.Destroying:Once(clear))
			task.delay((track.Length and track.Length > 0) and track.Length or 1.2, clear)
		end))
	end)
end

---Should this M1 be swallowed because a blocking survivor is in front.
---@param abilityName string
local function shouldBlockM1(abilityName)
	if not tog("ABlkOn") or not killersFolder then
		return false
	end
	local char = localPlayer.Character
	local myRoot = char and char.Parent == killersFolder and char:FindFirstChild("HumanoidRootPart")
	if not myRoot then
		return false
	end
	if abilityName ~= (M1_NAMES[char.Name] or "Slash") then
		return false
	end

	local maxRange = tonumber(opt("ABlkRange", 18)) or 18
	local facingDot = tonumber(opt("ABlkDot", 0.65)) or 0.65
	for _, survivor in ipairs(survivorsFolder:GetChildren()) do
		if survivor:IsA("Model") and isBlocking(survivor) then
			local root = survivor:FindFirstChild("HumanoidRootPart")
			if root then
				local delta = root.Position - myRoot.Position
				local dist = delta.Magnitude
				if dist <= maxRange and (dist < 0.05 or myRoot.CFrame.LookVector:Dot(delta.Unit) > facingDot) then
					return true
				end
			end
		end
	end
	return false
end

if network and survivorsFolder then
	for _, model in ipairs(survivorsFolder:GetChildren()) do
		watchGuest(model)
	end
	table.insert(Ab.conns, survivorsFolder.ChildAdded:Connect(watchGuest))

	origFire = network.FireServerConnection
	local function onFire(self, ...)
		if not Host.unloaded then
			local first, _, third = ...
			if first == "UseActorAbility" and shouldBlockM1(third) then
				if tog("ABlkNotify") then
					pcall(function()
						starterGui:SetCore("SendNotification", { Title = "Anti Block", Text = "M1 blocked", Duration = 1.2 })
					end)
				end
				return
			end
		end
		return origFire(self, ...)
	end

	local hookFn = (typeof(hookfunction) == "function" and hookfunction) or (typeof(replaceclosure) == "function" and replaceclosure)
	local wrapper = typeof(newcclosure) == "function" and newcclosure(onFire) or onFire
	if hookFn then
		local ok, old = pcall(hookFn, network.FireServerConnection, wrapper)
		if ok and type(old) == "function" then
			origFire, Ab.hooked = old, true
		else
			network.FireServerConnection = onFire
			Ab.onFire = onFire
		end
	else
		network.FireServerConnection = onFire
		Ab.onFire = onFire
	end
end

-- UI.
local blockBox = Host.Tabs.Killer:AddRightGroupbox("Anti Block", "shield")
blockBox:AddToggle("ABlkOn", {
	Text = "Anti Block",
	Default = false,
	Tooltip = "Cancels your M1 while a blocking Guest is in front of you.",
})
blockBox:AddSlider("ABlkRange", {
	Text = "Max Range (studs)",
	Min = 5,
	Max = 40,
	Default = 18,
	Rounding = 0,
})
blockBox:AddSlider("ABlkDot", {
	Text = "Facing Threshold",
	Min = 0,
	Max = 1,
	Default = 0.65,
	Rounding = 2,
})
blockBox:AddToggle("ABlkNotify", {
	Text = "Notify",
	Default = false,
})

-- Cleanup.
table.insert(Host.cleanup, function()
	for _, connection in ipairs(Ab.conns) do
		pcall(function()
			connection:Disconnect()
		end)
	end
	if survivorsFolder then
		for _, survivor in ipairs(survivorsFolder:GetChildren()) do
			pcall(function()
				survivor:SetAttribute("isblocking", false)
			end)
		end
	end
	if network then
		if Ab.hooked and typeof(restorefunction) == "function" then
			pcall(restorefunction, network.FireServerConnection)
		elseif Ab.onFire and network.FireServerConnection == Ab.onFire then
			network.FireServerConnection = origFire
		end
	end
end)

end

-- Module: yukiGv.
local function yukiGvModule(...)
local Host = ...

-- Services.
local playersService = game:GetService("Players")
local replicatedStorage = game:GetService("ReplicatedStorage")
local collectionService = game:GetService("CollectionService")
local runService = game:GetService("RunService")
local workspaceService = game:GetService("Workspace")

local Library = Host.Lib
local localPlayer = playersService.LocalPlayer

---Read an option value.
local function opt(name, fallback)
	local option = Library.Options[name]
	if option == nil then
		return fallback
	end
	return option.Value
end

---Read a toggle value.
local function tog(name)
	local toggle = Library.Toggles[name]
	return toggle ~= nil and toggle.Value == true
end

-- Show Ghosts.
local GHOST_TAG = "Ghost"
local Sg = { fns = {}, conns = {}, running = false, charConn = nil }

---Find the game's ghost functions through the tag signal connections.
local function scanFunction(fn, depth)
	if type(fn) ~= "function" or depth > 3 then
		return
	end

	local ok, name = pcall(debug.info, fn, "n")
	if ok and (name == "showGhost" or name == "hideGhost" or name == "startPulse" or name == "stopPulse") then
		Sg.fns[name] = fn
	end

	local okUp, upvalues = pcall(debug.getupvalues, fn)
	if okUp and type(upvalues) == "table" then
		for _, value in pairs(upvalues) do
			if type(value) == "function" then
				scanFunction(value, depth + 1)
			end
		end
	end
end

---Resolve the four ghost functions.
---@return boolean
local function resolveGhostFunctions()
	Sg.fns = {}
	if typeof(getconnections) ~= "function" or typeof(debug) ~= "table" then
		return false
	end

	for _, signal in ipairs({
		collectionService:GetInstanceAddedSignal(GHOST_TAG),
		collectionService:GetInstanceRemovedSignal(GHOST_TAG),
	}) do
		for _, connection in ipairs(getconnections(signal)) do
			if type(connection.Function) == "function" then
				scanFunction(connection.Function, 0)
			end
		end
	end

	local fns = Sg.fns
	return fns.showGhost ~= nil and fns.hideGhost ~= nil and fns.startPulse ~= nil and fns.stopPulse ~= nil
end

---True while the local player is alive inside a match.
local function inMatch()
	local char = localPlayer.Character
	local playersFolder = workspaceService:FindFirstChild("Players")
	local map = workspaceService:FindFirstChild("Map")
	local ingame = map and map:FindFirstChild("Ingame")
	if not char or char:HasTag(GHOST_TAG) or not playersFolder or not ingame or not ingame:FindFirstChild("Map") then
		return false
	end
	return char.Parent == playersFolder:FindFirstChild("Killers") or char.Parent == playersFolder:FindFirstChild("Survivors")
end

---Remove the ghost marker billboards of a model.
local function clearMarkers(model)
	for _, descendant in ipairs(model:GetDescendants()) do
		if descendant:IsA("BillboardGui") then
			pcall(function()
				descendant:Destroy()
			end)
		end
	end

	local playerGui = localPlayer:FindFirstChildOfClass("PlayerGui")
	if playerGui then
		for _, gui in ipairs(playerGui:GetChildren()) do
			if gui:IsA("BillboardGui") and (gui.Name:lower():find("ghost") or gui.Adornee == model
				or (gui.Adornee and gui.Adornee:IsDescendantOf(model))) then
				pcall(function()
					gui:Destroy()
				end)
			end
		end
	end
end

---Show or hide one ghost.
local function toggleGhost(model, show)
	if not model or not model:IsA("Model") or model == localPlayer.Character then
		return
	end

	if show and inMatch() then
		pcall(Sg.fns.showGhost, model)
		pcall(Sg.fns.startPulse, model)
		clearMarkers(model)
	else
		pcall(Sg.fns.stopPulse, model)
		if model.Parent and model:HasTag(GHOST_TAG) then
			pcall(Sg.fns.hideGhost, model)
		end
	end
end

---Apply the current match state to every ghost.
local function syncGhosts()
	local ok = inMatch()
	for _, model in ipairs(collectionService:GetTagged(GHOST_TAG)) do
		toggleGhost(model, ok)
	end
end

---Re-sync whenever the character changes parent.
local function hookCharacter(character)
	if Sg.charConn then
		Sg.charConn:Disconnect()
		Sg.charConn = nil
	end
	if character then
		Sg.charConn = character:GetPropertyChangedSignal("Parent"):Connect(function()
			task.defer(syncGhosts)
		end)
	end
	task.defer(syncGhosts)
end

---Stop Show Ghosts and hide every ghost again.
local function stopGhosts()
	if not Sg.running then
		return
	end
	Sg.running = false
	if Sg.charConn then
		Sg.charConn:Disconnect()
		Sg.charConn = nil
	end
	for _, connection in ipairs(Sg.conns) do
		pcall(function()
			connection:Disconnect()
		end)
	end
	Sg.conns = {}
	for _, model in ipairs(collectionService:GetTagged(GHOST_TAG)) do
		toggleGhost(model, false)
	end
end

---Start Show Ghosts.
local function startGhosts()
	if Sg.running then
		return
	end
	if not resolveGhostFunctions() then
		Host.notify("Show Ghosts", "Could not find the ghost functions.")
		return
	end
	Sg.running = true

	table.insert(Sg.conns, collectionService:GetInstanceAddedSignal(GHOST_TAG):Connect(function(model)
		task.defer(toggleGhost, model, true)
	end))
	table.insert(Sg.conns, collectionService:GetInstanceRemovedSignal(GHOST_TAG):Connect(function(model)
		task.defer(toggleGhost, model, false)
	end))
	table.insert(Sg.conns, localPlayer.CharacterAdded:Connect(hookCharacter))

	local playerGui = localPlayer:FindFirstChildOfClass("PlayerGui")
	if playerGui then
		table.insert(Sg.conns, playerGui.ChildAdded:Connect(function(gui)
			if not (gui:IsA("BillboardGui") and inMatch()) then
				return
			end
			task.defer(function()
				local adornee = gui.Adornee
				local owner = adornee and adornee:FindFirstAncestorWhichIsA("Model")
				if gui.Name:lower():find("ghost") or (adornee and collectionService:HasTag(adornee, GHOST_TAG))
					or (owner and collectionService:HasTag(owner, GHOST_TAG)) then
					pcall(function()
						gui:Destroy()
					end)
				end
			end)
		end))
	end

	hookCharacter(localPlayer.Character)
end

-- Auto Phase.
local Phase = { active = false, lastCheck = 0, lastFire = 0, cooldown = 2.0 }
local PHASE_EVENT = localPlayer.Name .. "SkatePhase"
local VEE_ATTRIBUTES = { "Character", "Survivor", "EquippedSurvivor", "CharacterName", "Class" }
local VEE_ABILITIES = { sk8 = true, vandalism = true, broadcast = true, activatebattery = true }
local network, fallbackRemote

pcall(function()
	local netFolder = replicatedStorage:WaitForChild("Modules", 5):WaitForChild("Network", 5)
	fallbackRemote = netFolder:FindFirstChild("RemoteEvent")
	local netModule = netFolder:FindFirstChild("Network")
	if netModule then
		network = Host.require(netModule)
	end
end)

pcall(function()
	local config = Host.require(replicatedStorage.Assets.Survivors.Veeronica.Config)
	if type(config) == "table" and type(config.Sk8PhaseTime) == "number" then
		Phase.cooldown = config.Sk8PhaseTime + 0.5
	end
end)

---Does an instance carry a Veeronica attribute.
local function hasVeeAttribute(instance)
	for _, key in ipairs(VEE_ATTRIBUTES) do
		local value = instance:GetAttribute(key)
		if type(value) == "string" and value:lower():find("veeronica") then
			return true
		end
	end
	return false
end

---Is the local player an alive Veeronica survivor.
local function isVeeronica()
	local char = localPlayer.Character
	local humanoid = char and char:FindFirstChildOfClass("Humanoid")
	if not (char and humanoid and humanoid.Health > 0 and char:FindFirstChild("HumanoidRootPart")) then
		return false
	end

	local playersFolder = workspaceService:FindFirstChild("Players")
	local survivors = playersFolder and playersFolder:FindFirstChild("Survivors")
	local killers = playersFolder and playersFolder:FindFirstChild("Killers")
	if killers and char:IsDescendantOf(killers) then
		return false
	end

	local isSurvivor = (survivors and char:IsDescendantOf(survivors))
		or (not survivors and tostring(localPlayer:GetAttribute("Role") or char:GetAttribute("Role") or ""):lower() == "survivor")
	if not isSurvivor then
		return false
	end

	if humanoid:GetAttribute("Clanker") == true or char.Name:lower():find("veeronica") or hasVeeAttribute(char)
		or hasVeeAttribute(localPlayer) then
		return true
	end

	local data = localPlayer:FindFirstChild("PlayerData")
	local equipped = data and data:FindFirstChild("Equipped")
	local survivor = equipped and equipped:FindFirstChild("Survivor")
	if survivor and survivor:IsA("StringValue") and survivor.Value:lower():find("veeronica") then
		return true
	end

	local playerGui = localPlayer:FindFirstChildOfClass("PlayerGui")
	local mainUi = playerGui and playerGui:FindFirstChild("MainUI")
	local container = mainUi and mainUi:FindFirstChild("AbilityContainer")
	if container then
		for _, child in ipairs(container:GetChildren()) do
			if VEE_ABILITIES[child.Name:lower()] then
				return true
			end
		end
	end
	return false
end

---Closest alive killer inside the range.
local function getClosestKiller(char, rootPart, maxRange)
	local playersFolder = workspaceService:FindFirstChild("Players")
	local killers = playersFolder and playersFolder:FindFirstChild("Killers")
	if not killers then
		return nil
	end

	local bestDistance, bestModel = maxRange, nil
	for _, killer in ipairs(killers:GetChildren()) do
		if killer:IsA("Model") and killer ~= char then
			local killerRoot = killer:FindFirstChild("HumanoidRootPart")
			local killerHumanoid = killer:FindFirstChildOfClass("Humanoid")
			if killerRoot and (not killerHumanoid or killerHumanoid.Health > 0) then
				local distance = (killerRoot.Position - rootPart.Position).Magnitude
				if distance < bestDistance then
					bestDistance, bestModel = distance, killer
				end
			end
		end
	end
	return bestModel
end

---Fire the phase event at a killer.
local function firePhase(killer)
	if network and type(network.FireServerConnection) == "function" then
		if pcall(network.FireServerConnection, network, PHASE_EVENT, "REMOTE_EVENT", killer) then
			return true
		end
	end
	if fallbackRemote and fallbackRemote.Parent then
		return pcall(fallbackRemote.FireServer, fallbackRemote, PHASE_EVENT, { killer })
	end
	return false
end

local phaseConnection = runService.Heartbeat:Connect(function()
	if Host.unloaded or not tog("AutoPhase") then
		return
	end

	local now = os.clock()
	if now - Phase.lastCheck >= 0.25 then
		Phase.lastCheck = now
		Phase.active = isVeeronica()
	end

	local override = tonumber(opt("AutoPhaseCooldown", 0)) or 0
	local cooldown = override > 0 and override or Phase.cooldown
	if not Phase.active or now - Phase.lastFire < cooldown then
		return
	end

	local char = localPlayer.Character
	local rootPart = char and char:FindFirstChild("HumanoidRootPart")
	if not rootPart then
		return
	end

	if tog("AutoPhaseSkating") and not (rootPart:FindFirstChild("S8VFX") or rootPart:FindFirstChild("SkatePointer")
		or char:GetAttribute("NoFallSlow") == true) then
		return
	end

	local killer = getClosestKiller(char, rootPart, tonumber(opt("AutoPhaseRange", 18)) or 18)
	if killer and firePhase(killer) then
		Phase.lastFire = now
	end
end)

-- UI.
local ghostBox = Host.Tabs.General:AddLeftGroupbox("Show Ghosts", "skull")
ghostBox:AddToggle("SGOn", {
	Text = "Show Ghosts",
	Default = false,
	Tooltip = "Shows dead players as ghosts during a match.",
	Callback = function(value)
		if value then
			startGhosts()
		else
			stopGhosts()
		end
	end,
})

local veeTab = Host.veeSec
if veeTab then
	veeTab:AddToggle("AutoPhase", {
		Text = "Auto Phase",
		Default = false,
		Tooltip = "Phases through the closest killer in range while you are Veeronica.",
	})
	veeTab:AddSlider("AutoPhaseRange", {
		Text = "Phase Range (studs)",
		Min = 5,
		Max = 40,
		Default = 18,
		Rounding = 0,
	})
	veeTab:AddSlider("AutoPhaseCooldown", {
		Text = "Phase Cooldown (s, 0 = auto)",
		Min = 0,
		Max = 6,
		Default = 0,
		Rounding = 1,
	})
	veeTab:AddToggle("AutoPhaseSkating", {
		Text = "Only While Skating",
		Default = false,
	})
end

-- Cleanup.
table.insert(Host.cleanup, function()
	stopGhosts()
	pcall(function()
		phaseConnection:Disconnect()
	end)
end)

end

-- Load the feature modules.
runModule("VexSaken", vexModule)
runModule("Core A", coreAModule)
runModule("Core B", coreBModule)
runModule("Sixer Auto Bite", sixerModule)
runModule("Item Reach", itemReachModule)
runModule("Chance & Shedletsky", csModule)
runModule("Extras", extraModule)
runModule("ESP", nespModule)
runModule("Two Time", twoTimeModule)
runModule("More", moreModule)
runModule("Elliot", elliotModule)
runModule("Casino", casinoModule)
runModule("Yuki", yukiModule)
runModule("Yuki Backpack and Riddles", yukiBpModule)
runModule("Yuki Anti Block", yukiAbModule)
runModule("Yuki Ghosts and Phase", yukiGvModule)

-- Menu keybind, themes and configs.
do
	local menuGroup = settingsTab:AddLeftGroupbox("Menu", "wrench")
	menuGroup:AddLabel("Menu bind"):AddKeyPicker("MenuKeybind", {
		Default = "K",
		NoUI = true,
		Text = "Menu keybind",
	})
	menuGroup:AddButton({
		Text = "Unload",
		Func = unload,
	})
	Library.ToggleKeybind = Library.Options.MenuKeybind

	if ThemeManager and SaveManager then
		ThemeManager:SetLibrary(Library)
		SaveManager:SetLibrary(Library)
		SaveManager:IgnoreThemeSettings()
		SaveManager:SetIgnoreIndexes({ "MenuKeybind" })
		ThemeManager:SetFolder(CONFIG_FOLDER)
		SaveManager:SetFolder(CONFIG_FOLDER .. "/Forsaken")
		SaveManager:BuildConfigSection(settingsTab)
		ThemeManager:ApplyToTab(settingsTab)

		-- Wait for the modules to finish booting before restoring a saved config.
		task.delay(1.0, function()
			for _, toggle in pairs(Library.Toggles) do
				if toggle.Value == true then
					pcall(toggle.SetValue, toggle, false)
				end
			end
		end)
		task.delay(1.5, function()
			if not Host.unloaded then
				pcall(function()
					SaveManager:LoadAutoloadConfig()
				end)
			end
		end)
	end
end

Host.notify("YukiSaken", "Loaded. Press K to toggle the menu.")

-- Play the load sound.
task.spawn(function()
	pcall(function()
		local sound = Instance.new("Sound")
		sound.SoundId = "rbxassetid://89855480423745"
		sound.Volume = 1
		sound.Parent = game:GetService("SoundService")
		sound.Ended:Once(function()
			sound:Destroy()
		end)
		sound:Play()
		task.delay(10, function()
			if sound.Parent then
				sound:Destroy()
			end
		end)
	end)
end)
