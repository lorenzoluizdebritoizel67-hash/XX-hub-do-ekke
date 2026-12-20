==================================================================
ARQUIVO: 01_Config.lua
==================================================================
-- LOCAL: ReplicatedStorage > HubShared (Folder) > Config (ModuleScript)
return {
	HubName = "xX_Xx Hub",

	-- Economia
	StartCash = 500,
	BuyCost = 250,
	MaxBrainrots = 12,
	StateInterval = 1, -- segundos entre atualizações enviadas ao cliente

	-- Base
	BaseSize = Vector3.new(60, 1, 60),
	BaseWallHeight = 16,
	BaseSpacing = 90,
	BaseZ = 150,
	LockDuration = 45,
	LockCooldown = 30,
	IntrusionCheckInterval = 0.5,
	IntrusionNoticeCooldown = 8,
}


==================================================================
ARQUIVO: 02_BrainrotData.lua
==================================================================
-- LOCAL: ReplicatedStorage > HubShared (Folder) > BrainrotData (ModuleScript)
local BrainrotData = {}

BrainrotData.Brainrots = {
	{ Name = "Bananini", Income = 2, Weight = 45 },
	{ Name = "Lirilu", Income = 6, Weight = 28 },
	{ Name = "Cappuccio", Income = 15, Weight = 15 },
	{ Name = "Bombardo", Income = 40, Weight = 8 },
	{ Name = "Tralalu", Income = 120, Weight = 3 },
	{ Name = "Sahurao", Income = 400, Weight = 1 },
}

BrainrotData.Mutations = {
	{ Name = "Normal", Multiplier = 1, Weight = 70 },
	{ Name = "Gold", Multiplier = 1.5, Weight = 18 },
	{ Name = "Diamond", Multiplier = 2.5, Weight = 8 },
	{ Name = "Rainbow", Multiplier = 5, Weight = 4 },
}

local function weightedPick(list)
	local total = 0
	for _, e in ipairs(list) do
		total += e.Weight
	end
	local r = math.random() * total
	for _, e in ipairs(list) do
		r -= e.Weight
		if r <= 0 then
			return e
		end
	end
	return list[#list]
end

local function find(list, name)
	for _, e in ipairs(list) do
		if e.Name == name then
			return e
		end
	end
	return nil
end

function BrainrotData.Create(brainrotName, mutationName)
	local b = find(BrainrotData.Brainrots, brainrotName)
	local m = find(BrainrotData.Mutations, mutationName)
	assert(b and m, "Brainrot ou mutação inexistente")
	return { Name = b.Name, Mutation = m.Name, Multiplier = m.Multiplier, Income = b.Income * m.Multiplier }
end

function BrainrotData.Roll()
	local b = weightedPick(BrainrotData.Brainrots)
	local m = weightedPick(BrainrotData.Mutations)
	return { Name = b.Name, Mutation = m.Name, Multiplier = m.Multiplier, Income = b.Income * m.Multiplier }
end

return BrainrotData


==================================================================
ARQUIVO: 03_Remotes.lua
==================================================================
-- LOCAL: ReplicatedStorage > HubShared (Folder) > Remotes (ModuleScript)
-- O servidor cria os RemoteEvents; o cliente espera por eles.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local NAMES = { "State", "Action", "Intrusion", "Notify" }
local folder

if RunService:IsServer() then
	folder = ReplicatedStorage:FindFirstChild("HubRemotes")
	if not folder then
		folder = Instance.new("Folder")
		folder.Name = "HubRemotes"
		folder.Parent = ReplicatedStorage
	end
	for _, name in ipairs(NAMES) do
		if not folder:FindFirstChild(name) then
			local remote = Instance.new("RemoteEvent")
			remote.Name = name
			remote.Parent = folder
		end
	end
else
	folder = ReplicatedStorage:WaitForChild("HubRemotes")
end

local Remotes = {}
for _, name in ipairs(NAMES) do
	Remotes[name] = folder:WaitForChild(name)
end

return Remotes


==================================================================
ARQUIVO: 04_BrainrotService.lua
==================================================================
-- LOCAL: ServerScriptService > xXHubServer (Script) > BrainrotService (ModuleScript)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("HubShared")
local Config = require(Shared:WaitForChild("Config"))
local BrainrotData = require(Shared:WaitForChild("BrainrotData"))

local Service = {}
local Data = {}

local function indexKey(b)
	return b.Name .. "|" .. b.Mutation
end

local function addBrainrot(d, brainrot)
	brainrot.Id = d.NextId
	d.NextId += 1
	table.insert(d.Brainrots, brainrot)
	return brainrot
end

function Service.Init(player)
	local d = {
		Cash = Config.StartCash,
		Pending = 0,
		TotalCollected = 0,
		NextId = 1,
		Brainrots = {},
		Index = {},
	}
	Data[player] = d
	addBrainrot(d, BrainrotData.Create("Bananini", "Normal"))
end

function Service.Remove(player)
	Data[player] = nil
end

function Service.Tick(dt)
	for _, d in pairs(Data) do
		local income = 0
		for _, b in ipairs(d.Brainrots) do
			income += b.Income
		end
		d.Pending += income * dt
	end
end

function Service.Collect(player)
	local d = Data[player]
	if not d then
		return 0
	end
	local amount = d.Pending
	d.Pending = 0
	d.Cash += amount
	d.TotalCollected += amount
	return amount
end

function Service.Buy(player)
	local d = Data[player]
	if not d then
		return nil, "Dados não encontrados."
	end
	if #d.Brainrots >= Config.MaxBrainrots then
		return nil, "Sua base está cheia."
	end
	if d.Cash < Config.BuyCost then
		return nil, "Dinheiro insuficiente."
	end
	d.Cash -= Config.BuyCost
	return addBrainrot(d, BrainrotData.Roll())
end

function Service.RegisterIndex(player, id)
	local d = Data[player]
	if not d then
		return false, "Dados não encontrados."
	end
	for _, b in ipairs(d.Brainrots) do
		if b.Id == id then
			local key = indexKey(b)
			if d.Index[key] then
				return false, "Já registrado na Index."
			end
			d.Index[key] = true
			return true, b.Name .. " [" .. b.Mutation .. "]"
		end
	end
	return false, "Brainrot não encontrado."
end

function Service.RegisterAll(player)
	local d = Data[player]
	if not d then
		return 0
	end
	local count = 0
	for _, b in ipairs(d.Brainrots) do
		local key = indexKey(b)
		if not d.Index[key] then
			d.Index[key] = true
			count += 1
		end
	end
	return count
end

function Service.Snapshot(player)
	local d = Data[player]
	if not d then
		return nil
	end
	local list, income = {}, 0
	for _, b in ipairs(d.Brainrots) do
		income += b.Income
		table.insert(list, {
			Id = b.Id,
			Name = b.Name,
			Mutation = b.Mutation,
			Multiplier = b.Multiplier,
			Income = b.Income,
			Indexed = d.Index[indexKey(b)] == true,
		})
	end
	return {
		Cash = d.Cash,
		Pending = d.Pending,
		IncomePerSecond = income,
		TotalCollected = d.TotalCollected,
		BuyCost = Config.BuyCost,
		Capacity = Config.MaxBrainrots,
		Brainrots = list,
	}
end

return Service


==================================================================
ARQUIVO: 05_BaseService.lua
==================================================================
-- LOCAL: ServerScriptService > xXHubServer (Script) > BaseService (ModuleScript)
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Config = require(ReplicatedStorage:WaitForChild("HubShared"):WaitForChild("Config"))

local BaseService = {}
local bases = {}
local usedSlots = {}
local lastNotice = {}
local overlap = OverlapParams.new()

local function makePart(parent, name, size, cf, color, material, transparency)
	local p = Instance.new("Part")
	p.Name = name
	p.Size = size
	p.CFrame = cf
	p.Anchored = true
	p.Color = color
	p.Material = material or Enum.Material.SmoothPlastic
	p.Transparency = transparency or 0
	p.TopSurface = Enum.SurfaceType.Smooth
	p.BottomSurface = Enum.SurfaceType.Smooth
	p.Parent = parent
	return p
end

local function applyDoor(info)
	if info.Locked then
		info.Door.Transparency = 0.35
		info.Door.CanCollide = true
	else
		info.Door.Transparency = 1
		info.Door.CanCollide = false
	end
end

local function unlock(info)
	info.Locked = false
	info.CooldownEnd = os.clock() + Config.LockCooldown
	applyDoor(info)
end

function BaseService.Teleport(player)
	local info = bases[player]
	local character = player.Character
	if info and character and character:FindFirstChild("HumanoidRootPart") then
		character:PivotTo(info.SpawnCFrame)
	end
end

function BaseService.Create(player)
	if bases[player] then
		return
	end
	local slot = 1
	while usedSlots[slot] do
		slot += 1
	end
	usedSlots[slot] = true

	local size = Config.BaseSize
	local h = Config.BaseWallHeight
	local origin = Vector3.new(slot * Config.BaseSpacing, 0.5, Config.BaseZ)
	local dark = Color3.fromRGB(12, 12, 12)
	local green = Color3.fromRGB(0, 255, 120)
	local wallColor = Color3.fromRGB(0, 90, 45)
	local wallY = origin.Y + 0.5 + h / 2

	local model = Instance.new("Model")
	model.Name = "Base_" .. player.UserId
	model:SetAttribute("OwnerUserId", player.UserId)

	makePart(model, "Floor", Vector3.new(size.X, 1, size.Z), CFrame.new(origin), dark)
	makePart(model, "WallBack", Vector3.new(size.X, h, 2), CFrame.new(origin.X, wallY, origin.Z - size.Z / 2), wallColor, Enum.Material.Neon, 0.3)
	makePart(model, "WallLeft", Vector3.new(2, h, size.Z), CFrame.new(origin.X - size.X / 2, wallY, origin.Z), wallColor, Enum.Material.Neon, 0.3)
	makePart(model, "WallRight", Vector3.new(2, h, size.Z), CFrame.new(origin.X + size.X / 2, wallY, origin.Z), wallColor, Enum.Material.Neon, 0.3)
	local door = makePart(model, "Door", Vector3.new(size.X, h, 2), CFrame.new(origin.X, wallY, origin.Z + size.Z / 2), green, Enum.Material.Neon, 1)
	door.CanCollide = false
	model.Parent = Workspace

	local info = {
		Model = model,
		Door = door,
		Slot = slot,
		Locked = false,
		LockEnd = 0,
		CooldownEnd = 0,
		Token = 0,
		SpawnCFrame = CFrame.new(origin.X, origin.Y + 4, origin.Z),
		ZoneCFrame = CFrame.new(origin.X, origin.Y + 10.5, origin.Z),
		ZoneSize = Vector3.new(size.X - 2, 20, size.Z - 2),
	}
	bases[player] = info
	lastNotice[player] = {}

	player.CharacterAdded:Connect(function(character)
		character:WaitForChild("HumanoidRootPart")
		task.wait()
		BaseService.Teleport(player)
	end)
	if player.Character then
		task.defer(BaseService.Teleport, player)
	end
end

function BaseService.Remove(player)
	local info = bases[player]
	if info then
		info.Model:Destroy()
		usedSlots[info.Slot] = nil
	end
	bases[player] = nil
	lastNotice[player] = nil
end

function BaseService.ToggleLock(player)
	local info = bases[player]
	if not info then
		return false, "Base não encontrada."
	end
	if info.Locked then
		unlock(info)
		return true, "Base destravada."
	end
	local now = os.clock()
	if now < info.CooldownEnd then
		return false, string.format("Aguarde %ds para travar novamente.", math.ceil(info.CooldownEnd - now))
	end
	info.Locked = true
	info.LockEnd = now + Config.LockDuration
	info.Token += 1
	local token = info.Token
	applyDoor(info)
	task.delay(Config.LockDuration, function()
		if bases[player] == info and info.Locked and info.Token == token then
			unlock(info)
		end
	end)
	return true, string.format("Base travada por %ds.", Config.LockDuration)
end

function BaseService.Status(player)
	local info = bases[player]
	if not info then
		return { Locked = false, LockRemaining = 0, CooldownRemaining = 0 }
	end
	local now = os.clock()
	if info.Locked then
		return { Locked = true, LockRemaining = math.max(0, math.ceil(info.LockEnd - now)), CooldownRemaining = 0 }
	end
	return { Locked = false, LockRemaining = 0, CooldownRemaining = math.max(0, math.ceil(info.CooldownEnd - now)) }
end

-- Chama onIntruder(dono, invasor) para cada jogador estranho dentro de uma base
function BaseService.Scan(onIntruder)
	local now = os.clock()
	for owner, info in pairs(bases) do
		local found = {}
		for _, p in ipairs(Workspace:GetPartBoundsInBox(info.ZoneCFrame, info.ZoneSize, overlap)) do
			local model = p:FindFirstAncestorOfClass("Model")
			local plr = model and Players:GetPlayerFromCharacter(model)
			if plr and plr ~= owner then
				found[plr] = true
			end
		end
		local notices = lastNotice[owner]
		if notices then
			for plr in pairs(found) do
				if now - (notices[plr] or -math.huge) >= Config.IntrusionNoticeCooldown then
					notices[plr] = now
					onIntruder(owner, plr)
				end
			end
		end
	end
end

return BaseService


==================================================================
ARQUIVO: 06_xXHubServer.server.lua
==================================================================
-- LOCAL: ServerScriptService > xXHubServer (Script)
-- Filhos (ModuleScripts): BaseService, BrainrotService
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Shared = ReplicatedStorage:WaitForChild("HubShared")
local Config = require(Shared:WaitForChild("Config"))
local Remotes = require(Shared:WaitForChild("Remotes"))
local BaseService = require(script:WaitForChild("BaseService"))
local Brainrot = require(script:WaitForChild("BrainrotService"))

local COOLDOWNS = {
	Collect = 1,
	ToggleLock = 0.5,
	Teleport = 2,
	Buy = 0.5,
	RegisterIndex = 0.2,
	RegisterAll = 1,
}
local lastUse = {}

local function allowed(player, action)
	local cd = COOLDOWNS[action]
	if not cd then
		return false
	end
	lastUse[player] = lastUse[player] or {}
	local now = os.clock()
	if now - (lastUse[player][action] or -math.huge) < cd then
		return false
	end
	lastUse[player][action] = now
	return true
end

local function money(n)
	return string.format("$%d", math.floor(n))
end

local function notify(player, title, text, kind)
	Remotes.Notify:FireClient(player, title, text, kind)
end

local function pushState(player)
	local snap = Brainrot.Snapshot(player)
	if snap then
		snap.Base = BaseService.Status(player)
		Remotes.State:FireClient(player, snap)
	end
end

local function onPlayerAdded(player)
	Brainrot.Init(player)
	BaseService.Create(player)
	task.delay(1, function()
		if player.Parent then
			notify(player, Config.HubName, "Base criada! Use o painel para gerenciar.", "success")
			pushState(player)
		end
	end)
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in ipairs(Players:GetPlayers()) do
	task.spawn(onPlayerAdded, player)
end

Players.PlayerRemoving:Connect(function(player)
	Brainrot.Remove(player)
	BaseService.Remove(player)
	lastUse[player] = nil
end)

Remotes.Action.OnServerEvent:Connect(function(player, action, arg)
	if typeof(action) ~= "string" or not allowed(player, action) then
		return
	end

	if action == "Collect" then
		local amount = Brainrot.Collect(player)
		if arg ~= true then
			if amount > 0 then
				notify(player, "💵 Coleta", "Você coletou " .. money(amount) .. ".", "success")
			else
				notify(player, "💵 Coleta", "Nada para coletar ainda.", "warning")
			end
		end
	elseif action == "ToggleLock" then
		local ok, msg = BaseService.ToggleLock(player)
		notify(player, "🛡️ Defesa", msg, ok and "success" or "warning")
	elseif action == "Teleport" then
		BaseService.Teleport(player)
	elseif action == "Buy" then
		local b, reason = Brainrot.Buy(player)
		if b then
			notify(player, "🧬 Novo brainrot", string.format("%s [%s] — %s/s", b.Name, b.Mutation, money(b.Income)), "success")
		else
			notify(player, "🧬 Compra", reason, "warning")
		end
	elseif action == "RegisterIndex" then
		if typeof(arg) ~= "number" then
			return
		end
		local ok, msg = Brainrot.RegisterIndex(player, math.floor(arg))
		notify(player, "📖 Index", ok and (msg .. " registrado!") or msg, ok and "success" or "warning")
	elseif action == "RegisterAll" then
		local n = Brainrot.RegisterAll(player)
		notify(player, "📖 Index", n > 0 and (n .. " registrado(s) na Index.") or "Nada novo para registrar.", n > 0 and "success" or "info")
	end

	pushState(player)
end)

-- Loop de renda + envio de estado
task.spawn(function()
	local last = os.clock()
	while true do
		task.wait(Config.StateInterval)
		local now = os.clock()
		Brainrot.Tick(now - last)
		last = now
		for _, player in ipairs(Players:GetPlayers()) do
			pushState(player)
		end
	end
end)

-- Loop de detecção de invasão
task.spawn(function()
	while true do
		task.wait(Config.IntrusionCheckInterval)
		BaseService.Scan(function(owner, intruder)
			Remotes.Intrusion:FireClient(owner, intruder.DisplayName)
		end)
	end
end)


==================================================================
ARQUIVO: 07_Theme.lua
==================================================================
-- LOCAL: StarterPlayer > StarterPlayerScripts > xXHub (LocalScript) > Theme (ModuleScript)
local Theme = {
	Background = Color3.fromRGB(8, 8, 8),
	Panel = Color3.fromRGB(14, 14, 14),
	Element = Color3.fromRGB(22, 22, 22),
	Off = Color3.fromRGB(48, 48, 48),
	Accent = Color3.fromRGB(0, 255, 120),
	AccentDark = Color3.fromRGB(0, 110, 55),
	Info = Color3.fromRGB(120, 255, 200),
	Text = Color3.fromRGB(235, 255, 240),
	SubText = Color3.fromRGB(140, 170, 150),
	Danger = Color3.fromRGB(255, 60, 80),
	Warning = Color3.fromRGB(255, 200, 0),
	Font = Enum.Font.GothamBold,
	FontRegular = Enum.Font.Gotham,
	Tween = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
}

local function trim(s)
	return (string.gsub(s, "%.0$", ""))
end

function Theme.Money(n)
	if n >= 1e9 then
		return trim(string.format("$%.2f", n / 1e9)) .. "B"
	elseif n >= 1e6 then
		return trim(string.format("$%.2f", n / 1e6)) .. "M"
	elseif n >= 1e3 then
		return trim(string.format("$%.2f", n / 1e3)) .. "K"
	end
	return trim(string.format("$%.1f", n))
end

function Theme.Escape(s)
	s = string.gsub(s, "&", "&amp;")
	s = string.gsub(s, "<", "&lt;")
	s = string.gsub(s, ">", "&gt;")
	return s
end

return Theme


==================================================================
ARQUIVO: 08_Notify.lua
==================================================================
-- LOCAL: StarterPlayerScripts > xXHub (LocalScript) > Notify (ModuleScript)
local TweenService = game:GetService("TweenService")
local Theme = require(script.Parent.Theme)

local Notify = { Enabled = true, Max = 4 }
local container
local active = {}
local counter = 0

local kindColors = {
	success = Theme.Accent,
	info = Theme.Info,
	warning = Theme.Warning,
	danger = Theme.Danger,
}

local function dismiss(wrapper)
	if not wrapper or not wrapper.Parent or wrapper:GetAttribute("Closing") then
		return
	end
	wrapper:SetAttribute("Closing", true)
	local idx = table.find(active, wrapper)
	if idx then
		table.remove(active, idx)
	end
	local card = wrapper:FindFirstChild("Card")
	if card then
		local t = TweenService:Create(card, TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
			Position = UDim2.new(1, 40, 0, 0),
		})
		t.Completed:Once(function()
			wrapper:Destroy()
		end)
		t:Play()
	else
		wrapper:Destroy()
	end
end

function Notify.Init(gui)
	container = Instance.new("Frame")
	container.Name = "Notifications"
	container.AnchorPoint = Vector2.new(1, 0)
	container.Position = UDim2.new(1, -10, 0, 48)
	container.Size = UDim2.new(0, 260, 1, -60)
	container.BackgroundTransparency = 1
	container.Parent = gui

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 6)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = container
end

function Notify.Push(title, text, kind, duration)
	if not Notify.Enabled or not container then
		return
	end
	duration = duration or 4
	local color = kindColors[kind or "info"] or Theme.Accent
	counter += 1

	local wrapper = Instance.new("Frame")
	wrapper.Name = "Wrapper"
	wrapper.Size = UDim2.new(1, 0, 0, 62)
	wrapper.BackgroundTransparency = 1
	wrapper.LayoutOrder = counter
	wrapper.Parent = container

	local card = Instance.new("Frame")
	card.Name = "Card"
	card.Size = UDim2.fromScale(1, 1)
	card.Position = UDim2.new(1, 40, 0, 0)
	card.BackgroundColor3 = Theme.Panel
	card.BorderSizePixel = 0
	card.Parent = wrapper
	Instance.new("UICorner", card).CornerRadius = UDim.new(0, 8)
	local stroke = Instance.new("UIStroke")
	stroke.Color = color
	stroke.Thickness = 1
	stroke.Parent = card

	local bar = Instance.new("Frame")
	bar.Size = UDim2.new(0, 4, 1, -12)
	bar.Position = UDim2.fromOffset(6, 6)
	bar.BackgroundColor3 = color
	bar.BorderSizePixel = 0
	bar.Parent = card
	Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 2)

	local titleLabel = Instance.new("TextLabel")
	titleLabel.Size = UDim2.new(1, -24, 0, 20)
	titleLabel.Position = UDim2.fromOffset(18, 4)
	titleLabel.BackgroundTransparency = 1
	titleLabel.Text = title
	titleLabel.TextColor3 = color
	titleLabel.Font = Theme.Font
	titleLabel.TextSize = 14
	titleLabel.TextXAlignment = Enum.TextXAlignment.Left
	titleLabel.Parent = card

	local body = Instance.new("TextLabel")
	body.Size = UDim2.new(1, -24, 0, 34)
	body.Position = UDim2.fromOffset(18, 24)
	body.BackgroundTransparency = 1
	body.Text = text
	body.TextColor3 = Theme.Text
	body.Font = Theme.FontRegular
	body.TextSize = 12
	body.TextWrapped = true
	body.TextTruncate = Enum.TextTruncate.AtEnd
	body.TextXAlignment = Enum.TextXAlignment.Left
	body.TextYAlignment = Enum.TextYAlignment.Top
	body.Parent = card

	TweenService:Create(card, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
		Position = UDim2.new(0, 0, 0, 0),
	}):Play()

	table.insert(active, wrapper)
	if #active > Notify.Max then
		dismiss(active[1])
	end
	task.delay(duration, function()
		dismiss(wrapper)
	end)
end

return Notify


==================================================================
ARQUIVO: 09_Window.lua
==================================================================
-- LOCAL: StarterPlayerScripts > xXHub (LocalScript) > Window (ModuleScript)
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Theme = require(script.Parent.Theme)

local Window = {}
Window.__index = Window
local Tab = {}
Tab.__index = Tab

local function new(class, props, parent)
	local inst = Instance.new(class)
	for k, v in pairs(props) do
		inst[k] = v
	end
	inst.Parent = parent
	return inst
end

local function corner(inst, radius)
	return new("UICorner", { CornerRadius = UDim.new(0, radius) }, inst)
end

local function stroke(inst, color, thickness)
	return new("UIStroke", {
		Color = color,
		Thickness = thickness or 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, inst)
end

local function tween(inst, props, info)
	local t = TweenService:Create(inst, info or Theme.Tween, props)
	t:Play()
	return t
end

local function safe(callback, ...)
	if not callback then
		return
	end
	local ok, err = pcall(callback, ...)
	if not ok then
		warn("[xX_Xx Hub] erro em callback: " .. tostring(err))
	end
end

local function isPointer(input)
	return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end

local function isMove(input)
	return input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch
end

------------------------------------------------------------------ Window

function Window.new(gui, title)
	local self = setmetatable({}, Window)
	self.Tabs = {}
	self.Visible = true

	local camera = workspace.CurrentCamera
	while not camera do
		task.wait()
		camera = workspace.CurrentCamera
	end
	local viewport = camera.ViewportSize
	local width = math.clamp(viewport.X * 0.92, 300, 580)
	local height = math.clamp(viewport.Y * 0.84, 240, 420)
	local sidebarWidth = width < 420 and 84 or 110

	local main = new("Frame", {
		Name = "Main",
		Size = UDim2.fromOffset(width, height),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		BackgroundColor3 = Theme.Background,
		BorderSizePixel = 0,
		ClipsDescendants = true,
	}, gui)
	corner(main, 10)
	stroke(main, Theme.Accent, 1.5)
	local scale = new("UIScale", { Scale = 0 }, main)

	local bar = new("Frame", {
		Name = "TitleBar",
		Size = UDim2.new(1, 0, 0, 36),
		BackgroundColor3 = Theme.Panel,
		BorderSizePixel = 0,
	}, main)
	new("TextLabel", {
		Size = UDim2.new(1, -50, 1, 0),
		Position = UDim2.fromOffset(12, 0),
		BackgroundTransparency = 1,
		Text = title,
		TextColor3 = Theme.Accent,
		Font = Theme.Font,
		TextSize = 16,
		TextXAlignment = Enum.TextXAlignment.Left,
	}, bar)
	new("Frame", {
		Size = UDim2.new(1, 0, 0, 1),
		Position = UDim2.new(0, 0, 1, -1),
		BackgroundColor3 = Theme.Accent,
		BackgroundTransparency = 0.5,
		BorderSizePixel = 0,
	}, bar)
	local minimize = new("TextButton", {
		Size = UDim2.fromOffset(32, 26),
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -6, 0.5, 0),
		BackgroundColor3 = Theme.Element,
		Text = "–",
		TextColor3 = Theme.Accent,
		Font = Theme.Font,
		TextSize = 18,
		AutoButtonColor = false,
	}, bar)
	corner(minimize, 6)

	local sidebar = new("ScrollingFrame", {
		Name = "Sidebar",
		Position = UDim2.fromOffset(0, 36),
		Size = UDim2.new(0, sidebarWidth, 1, -36),
		BackgroundColor3 = Theme.Panel,
		BorderSizePixel = 0,
		ScrollBarThickness = 0,
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		CanvasSize = UDim2.new(),
	}, main)
	new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, sidebar)
	new("UIPadding", {
		PaddingTop = UDim.new(0, 8),
		PaddingLeft = UDim.new(0, 6),
		PaddingRight = UDim.new(0, 6),
	}, sidebar)

	local content = new("Frame", {
		Name = "Content",
		Position = UDim2.new(0, sidebarWidth, 0, 36),
		Size = UDim2.new(1, -sidebarWidth, 1, -36),
		BackgroundTransparency = 1,
	}, main)

	-- Botão flutuante (abrir/fechar) — funciona no toque
	local float = new("TextButton", {
		Name = "FloatingToggle",
		Size = UDim2.fromOffset(44, 44),
		Position = UDim2.new(0, 10, 0.5, -22),
		BackgroundColor3 = Theme.Background,
		Text = "xX",
		TextColor3 = Theme.Accent,
		Font = Theme.Font,
		TextSize = 16,
		AutoButtonColor = false,
	}, gui)
	corner(float, 22)
	stroke(float, Theme.Accent, 1.5)

	self.Gui, self.Main, self.Scale, self.Sidebar, self.Content = gui, main, scale, sidebar, content

	-- Arrastar (mouse e toque)
	local dragging, dragStart, startPos, dragInput = false, nil, nil, nil
	bar.InputBegan:Connect(function(input)
		if isPointer(input) then
			dragging = true
			dragStart = input.Position
			startPos = main.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)
	bar.InputChanged:Connect(function(input)
		if isMove(input) then
			dragInput = input
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == dragInput then
			local d = input.Position - dragStart
			main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)

	float.Activated:Connect(function()
		self:SetVisible(not self.Visible)
	end)
	minimize.Activated:Connect(function()
		self:SetVisible(false)
	end)

	self:SetVisible(true)
	return self
end

function Window:SetVisible(visible)
	self.Visible = visible
	if visible then
		self.Main.Visible = true
		tween(self.Scale, { Scale = 1 }, TweenInfo.new(0.28, Enum.EasingStyle.Back, Enum.EasingDirection.Out))
	else
		local t = tween(self.Scale, { Scale = 0 }, TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.In))
		t.Completed:Once(function()
			if not self.Visible then
				self.Main.Visible = false
			end
		end)
	end
end

function Window:Center()
	self.Main.Position = UDim2.fromScale(0.5, 0.5)
end

function Window:Select(tab)
	for _, t in ipairs(self.Tabs) do
		local on = t == tab
		t.Page.Visible = on
		tween(t.Button, { BackgroundColor3 = on and Theme.AccentDark or Theme.Element })
		t.Button.TextColor3 = on and Theme.Text or Theme.SubText
	end
end

function Window:AddTab(name)
	local tab = setmetatable({ Count = 0 }, Tab)
	tab.Button = new("TextButton", {
		Size = UDim2.new(1, 0, 0, 38),
		BackgroundColor3 = Theme.Element,
		Text = name,
		TextColor3 = Theme.SubText,
		Font = Theme.Font,
		TextSize = 12,
		TextWrapped = true,
		AutoButtonColor = false,
		LayoutOrder = #self.Tabs + 1,
	}, self.Sidebar)
	corner(tab.Button, 6)

	tab.Page = new("ScrollingFrame", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 3,
		ScrollBarImageColor3 = Theme.Accent,
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		CanvasSize = UDim2.new(),
		Visible = false,
	}, self.Content)
	new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, tab.Page)
	new("UIPadding", {
		PaddingTop = UDim.new(0, 8),
		PaddingBottom = UDim.new(0, 8),
		PaddingLeft = UDim.new(0, 8),
		PaddingRight = UDim.new(0, 10),
	}, tab.Page)

	table.insert(self.Tabs, tab)
	tab.Button.Activated:Connect(function()
		self:Select(tab)
	end)
	if #self.Tabs == 1 then
		self:Select(tab)
	end
	return tab
end

------------------------------------------------------------------ Tab

function Tab:_order()
	self.Count += 1
	return self.Count
end

function Tab:Section(text)
	new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 20),
		BackgroundTransparency = 1,
		Text = string.upper(text),
		TextColor3 = Theme.Accent,
		Font = Theme.Font,
		TextSize = 12,
		TextXAlignment = Enum.TextXAlignment.Left,
		LayoutOrder = self:_order(),
	}, self.Page)
end

function Tab:Label(text)
	local row = new("Frame", {
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundColor3 = Theme.Element,
		BorderSizePixel = 0,
		LayoutOrder = self:_order(),
	}, self.Page)
	corner(row, 6)
	new("UIPadding", {
		PaddingTop = UDim.new(0, 8),
		PaddingBottom = UDim.new(0, 8),
		PaddingLeft = UDim.new(0, 10),
		PaddingRight = UDim.new(0, 10),
	}, row)
	local label = new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		Text = text,
		RichText = true,
		TextWrapped = true,
		TextColor3 = Theme.Text,
		Font = Theme.FontRegular,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
	}, row)
	return {
		Instance = row,
		Set = function(t)
			label.Text = t
		end,
	}
end

function Tab:Button(text, callback)
	local btn = new("TextButton", {
		Size = UDim2.new(1, 0, 0, 38),
		BackgroundColor3 = Theme.Element,
		Text = text,
		TextColor3 = Theme.Text,
		Font = Theme.Font,
		TextSize = 13,
		TextWrapped = true,
		AutoButtonColor = false,
		LayoutOrder = self:_order(),
	}, self.Page)
	corner(btn, 6)
	stroke(btn, Theme.AccentDark, 1)
	btn.Activated:Connect(function()
		btn.BackgroundColor3 = Theme.AccentDark
		tween(btn, { BackgroundColor3 = Theme.Element })
		safe(callback)
	end)
	return {
		Instance = btn,
		SetText = function(t)
			btn.Text = t
		end,
	}
end

function Tab:Toggle(text, default, callback)
	local row = new("TextButton", {
		Size = UDim2.new(1, 0, 0, 40),
		BackgroundColor3 = Theme.Element,
		Text = "",
		AutoButtonColor = false,
		LayoutOrder = self:_order(),
	}, self.Page)
	corner(row, 6)
	new("TextLabel", {
		Size = UDim2.new(1, -66, 1, 0),
		Position = UDim2.fromOffset(10, 0),
		BackgroundTransparency = 1,
		Text = text,
		TextColor3 = Theme.Text,
		Font = Theme.FontRegular,
		TextSize = 13,
		TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left,
	}, row)
	local track = new("Frame", {
		Size = UDim2.fromOffset(46, 22),
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -10, 0.5, 0),
		BackgroundColor3 = Theme.Off,
		BorderSizePixel = 0,
	}, row)
	corner(track, 11)
	local knob = new("Frame", {
		Size = UDim2.fromOffset(18, 18),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 2, 0.5, 0),
		BackgroundColor3 = Theme.Text,
		BorderSizePixel = 0,
	}, track)
	corner(knob, 9)

	local state = default and true or false
	local function render(animate)
		local pos = state and UDim2.new(1, -20, 0.5, 0) or UDim2.new(0, 2, 0.5, 0)
		local col = state and Theme.Accent or Theme.Off
		if animate then
			tween(knob, { Position = pos })
			tween(track, { BackgroundColor3 = col })
		else
			knob.Position = pos
			track.BackgroundColor3 = col
		end
	end
	render(false)

	local obj = {}
	function obj.Set(v, silent)
		state = v and true or false
		render(true)
		if not silent then
			safe(callback, state)
		end
	end
	function obj.Get()
		return state
	end
	row.Activated:Connect(function()
		obj.Set(not state)
	end)
	return obj
end

function Tab:Slider(text, min, max, default, callback, suffix)
	suffix = suffix or ""
	local row = new("Frame", {
		Size = UDim2.new(1, 0, 0, 52),
		BackgroundColor3 = Theme.Element,
		BorderSizePixel = 0,
		LayoutOrder = self:_order(),
	}, self.Page)
	corner(row, 6)
	local label = new("TextLabel", {
		Size = UDim2.new(1, -20, 0, 20),
		Position = UDim2.fromOffset(10, 4),
		BackgroundTransparency = 1,
		TextColor3 = Theme.Text,
		Font = Theme.FontRegular,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
	}, row)
	local hit = new("TextButton", {
		Size = UDim2.new(1, -20, 0, 24),
		Position = UDim2.fromOffset(10, 24),
		BackgroundTransparency = 1,
		Text = "",
		AutoButtonColor = false,
	}, row)
	local bar = new("Frame", {
		Size = UDim2.new(1, 0, 0, 6),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.fromScale(0, 0.5),
		BackgroundColor3 = Theme.Off,
		BorderSizePixel = 0,
	}, hit)
	corner(bar, 3)
	local fill = new("Frame", {
		Size = UDim2.fromScale(0, 1),
		BackgroundColor3 = Theme.Accent,
		BorderSizePixel = 0,
	}, bar)
	corner(fill, 3)
	local knob = new("Frame", {
		Size = UDim2.fromOffset(14, 14),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0, 0.5),
		BackgroundColor3 = Theme.Text,
		BorderSizePixel = 0,
	}, bar)
	corner(knob, 7)

	local value = math.clamp(default, min, max)
	local function render()
		local a = (value - min) / (max - min)
		fill.Size = UDim2.fromScale(a, 1)
		knob.Position = UDim2.fromScale(a, 0.5)
		label.Text = text .. ": " .. tostring(value) .. suffix
	end
	render()

	local dragging = false
	local function setFromX(x)
		local rel = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
		local v = math.floor(min + (max - min) * rel + 0.5)
		if v ~= value then
			value = v
			render()
			safe(callback, value)
		end
	end
	hit.InputBegan:Connect(function(input)
		if isPointer(input) then
			dragging = true
			setFromX(input.Position.X)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and isMove(input) then
			setFromX(input.Position.X)
		end
	end)
	UserInputService.InputEnded:Connect(function(input)
		if isPointer(input) then
			dragging = false
		end
	end)

	return {
		Get = function()
			return value
		end,
	}
end

function Tab:Selector(text, options, default, callback)
	local holder = new("Frame", {
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundColor3 = Theme.Element,
		BorderSizePixel = 0,
		LayoutOrder = self:_order(),
	}, self.Page)
	corner(holder, 6)
	new("UIPadding", {
		PaddingTop = UDim.new(0, 8),
		PaddingBottom = UDim.new(0, 8),
		PaddingLeft = UDim.new(0, 8),
		PaddingRight = UDim.new(0, 8),
	}, holder)
	new("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, holder)
	new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 18),
		BackgroundTransparency = 1,
		Text = text,
		TextColor3 = Theme.Text,
		Font = Theme.FontRegular,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		LayoutOrder = 0,
	}, holder)

	local buttons = {}
	local selected = default or 1
	local function render()
		for i, b in ipairs(buttons) do
			local on = i == selected
			tween(b, { BackgroundColor3 = on and Theme.AccentDark or Theme.Panel })
			b.TextColor3 = on and Theme.Text or Theme.SubText
		end
	end
	for i, opt in ipairs(options) do
		local b = new("TextButton", {
			Size = UDim2.new(1, 0, 0, 32),
			BackgroundColor3 = Theme.Panel,
			Text = opt,
			TextColor3 = Theme.SubText,
			Font = Theme.FontRegular,
			TextSize = 13,
			TextWrapped = true,
			AutoButtonColor = false,
			LayoutOrder = i,
		}, holder)
		corner(b, 5)
		b.Activated:Connect(function()
			selected = i
			render()
			safe(callback, i, opt)
		end)
		buttons[i] = b
	end
	render()

	return {
		Get = function()
			return selected
		end,
		Set = function(i)
			selected = i
			render()
			safe(callback, i, options[i])
		end,
	}
end

return Window


==================================================================
ARQUIVO: 10_PlayerTab.lua
==================================================================
-- LOCAL: StarterPlayerScripts > xXHub (LocalScript) > PlayerTab (ModuleScript)
-- 100% cliente: não depende do servidor.
local Players = game:GetService("Players")
local Theme = require(script.Parent.Theme)

local PlayerTab = {}

function PlayerTab.Init(window, Notify)
	local localPlayer = Players.LocalPlayer
	local tab = window:AddTab("👥 Player")

	local settings = {
		ESP = true,
		Names = true,
		Distance = true,
		Highlight = false,
		MaxDistance = 500,
		Alert = true,
		AlertRadius = 40,
	}
	local tags = {}
	local alerted = {}

	tab:Section("Identificação")
	tab:Toggle("Identificar jogadores (ESP)", true, function(v)
		settings.ESP = v
	end)
	tab:Toggle("Mostrar nomes", true, function(v)
		settings.Names = v
	end)
	tab:Toggle("Mostrar distância", true, function(v)
		settings.Distance = v
	end)
	tab:Toggle("Contorno (Highlight)", false, function(v)
		settings.Highlight = v
	end)
	tab:Slider("Distância máxima", 50, 1000, 500, function(v)
		settings.MaxDistance = v
	end, " studs")

	tab:Section("Alertas")
	tab:Toggle("Alertar jogadores próximos", true, function(v)
		settings.Alert = v
	end)
	tab:Slider("Raio de alerta", 10, 150, 40, function(v)
		settings.AlertRadius = v
	end, " studs")

	tab:Section("Mais próximos")
	local nearby = tab:Label("Nenhum jogador por perto.")

	local function removeTag(plr)
		local tag = tags[plr]
		if tag then
			if tag.Gui then
				tag.Gui:Destroy()
			end
			if tag.Highlight then
				tag.Highlight:Destroy()
			end
			tags[plr] = nil
		end
	end

	local function ensureTag(plr)
		local character = plr.Character
		local head = character and character:FindFirstChild("Head")
		if not head then
			removeTag(plr)
			return nil
		end
		local tag = tags[plr]
		if tag and tag.Head == head and tag.Gui.Parent then
			return tag
		end
		removeTag(plr)

		local gui = Instance.new("BillboardGui")
		gui.Name = "xXTag"
		gui.Adornee = head
		gui.AlwaysOnTop = true
		gui.Size = UDim2.fromOffset(160, 34)
		gui.StudsOffset = Vector3.new(0, 2.6, 0)

		local label = Instance.new("TextLabel")
		label.Size = UDim2.fromScale(1, 1)
		label.BackgroundTransparency = 1
		label.TextColor3 = Theme.Accent
		label.TextStrokeColor3 = Color3.new(0, 0, 0)
		label.TextStrokeTransparency = 0.3
		label.Font = Theme.Font
		label.TextSize = 13
		label.TextWrapped = true
		label.Parent = gui
		gui.Parent = head

		local hl = Instance.new("Highlight")
		hl.Name = "xXHighlight"
		hl.FillColor = Theme.Accent
		hl.OutlineColor = Theme.Accent
		hl.FillTransparency = 0.75
		hl.Enabled = false
		hl.Adornee = character
		hl.Parent = character

		tag = { Head = head, Gui = gui, Label = label, Highlight = hl }
		tags[plr] = tag
		return tag
	end

	local function step()
		local myChar = localPlayer.Character
		local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
		local list = {}

		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= localPlayer then
				local tag = ensureTag(plr)
				local root = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
				if tag and root and myRoot then
					local dist = (root.Position - myRoot.Position).Magnitude
					local visible = settings.ESP and dist <= settings.MaxDistance
					tag.Gui.Enabled = visible
					tag.Highlight.Enabled = visible and settings.Highlight

					local parts = {}
					if settings.Names then
						table.insert(parts, plr.DisplayName)
					end
					if settings.Distance then
						table.insert(parts, math.floor(dist) .. " studs")
					end
					tag.Label.Text = table.concat(parts, "\n")
					table.insert(list, { Name = plr.DisplayName, Dist = dist })

					if settings.Alert and dist <= settings.AlertRadius then
						if not alerted[plr] then
							alerted[plr] = true
							Notify.Push("⚠️ Jogador próximo", plr.DisplayName .. " está a " .. math.floor(dist) .. " studs.", "warning", 4)
						end
					elseif not settings.Alert or dist > settings.AlertRadius + 10 then
						alerted[plr] = nil
					end
				elseif tag then
					tag.Gui.Enabled = false
					tag.Highlight.Enabled = false
				end
			end
		end

		table.sort(list, function(a, b)
			return a.Dist < b.Dist
		end)
		local lines = {}
		for i = 1, math.min(5, #list) do
			lines[i] = string.format("%d. %s — <font color='#00FF78'>%d studs</font>", i, Theme.Escape(list[i].Name), math.floor(list[i].Dist))
		end
		nearby.Set(#lines > 0 and table.concat(lines, "\n") or "Nenhum jogador por perto.")
	end

	Players.PlayerRemoving:Connect(function(plr)
		removeTag(plr)
		alerted[plr] = nil
	end)

	task.spawn(function()
		while true do
			task.wait(0.25)
			local ok, err = pcall(step)
			if not ok then
				warn("[xX_Xx Hub] PlayerTab: " .. tostring(err))
			end
		end
	end)

	return {}
end

return PlayerTab


==================================================================
ARQUIVO: 11_DefenseTab.lua
==================================================================
-- LOCAL: StarterPlayerScripts > xXHub (LocalScript) > DefenseTab (ModuleScript)
-- Depende do SERVIDOR: detecção de invasão e travar a base (BaseService).
local Config = require(game:GetService("ReplicatedStorage"):WaitForChild("HubShared"):WaitForChild("Config"))
local Theme = require(script.Parent.Theme)

local DefenseTab = {}

function DefenseTab.Init(window, Notify, Remotes)
	local tab = window:AddTab("🛡️ Defesa")
	local cfg = { Alerts = true, AutoLock = false }
	local lastState
	local entries = {}

	tab:Section("Status da base")
	local status = tab:Label("Aguardando servidor...")
	local lockBtn = tab:Button("🔒 Travar base", function()
		Remotes.Action:FireServer("ToggleLock")
	end)
	tab:Button("🏠 Ir para minha base", function()
		Remotes.Action:FireServer("Teleport")
	end)

	tab:Section("Alertas")
	tab:Toggle("Alertas de invasão", true, function(v)
		cfg.Alerts = v
	end)
	tab:Toggle("Travar automaticamente ao detectar invasor", false, function(v)
		cfg.AutoLock = v
	end)

	tab:Section("Últimas invasões")
	local log = tab:Label("Nenhuma invasão registrada.")

	Remotes.Intrusion.OnClientEvent:Connect(function(name)
		if typeof(name) ~= "string" then
			return
		end
		table.insert(entries, 1, os.date("%H:%M:%S") .. " — " .. Theme.Escape(name))
		while #entries > 6 do
			table.remove(entries)
		end
		log.Set(table.concat(entries, "\n"))

		if cfg.Alerts then
			Notify.Push("🚨 Invasão detectada", name .. " entrou na sua base!", "danger", 6)
		end
		local base = lastState and lastState.Base
		if cfg.AutoLock and base and not base.Locked and base.CooldownRemaining == 0 then
			Remotes.Action:FireServer("ToggleLock")
		end
	end)

	return {
		OnState = function(state)
			lastState = state
			local b = state.Base
			if not b then
				return
			end
			if b.Locked then
				status.Set(string.format("🔒 <b>Base travada</b> — %ds restantes", b.LockRemaining))
				lockBtn.SetText("🔓 Destravar base")
			elseif b.CooldownRemaining > 0 then
				status.Set(string.format("🟢 <b>Base aberta</b> — recarga: %ds", b.CooldownRemaining))
				lockBtn.SetText(string.format("⏳ Recarga (%ds)", b.CooldownRemaining))
			else
				status.Set("🟢 <b>Base aberta</b> e monitorada.")
				lockBtn.SetText(string.format("🔒 Travar base (%ds)", Config.LockDuration))
			end
		end,
	}
end

return DefenseTab


==================================================================
ARQUIVO: 12_BrainrotTab.lua
==================================================================
-- LOCAL: StarterPlayerScripts > xXHub (LocalScript) > BrainrotTab (ModuleScript)
-- Os dados (renda, mutação, Index) vêm do SERVIDOR (BrainrotService).
local Theme = require(script.Parent.Theme)

local BrainrotTab = {}

local PRIORITIES = {
	"💰 Maior renda por segundo",
	"✨ Melhor mutação + rendimento",
	"📖 Ainda fora da Index",
}

local function ranked(list, priority)
	local pool = {}
	for _, b in ipairs(list) do
		if priority ~= 3 or not b.Indexed then
			table.insert(pool, b)
		end
	end
	table.sort(pool, function(a, b)
		if priority == 2 and a.Multiplier ~= b.Multiplier then
			return a.Multiplier > b.Multiplier
		end
		if a.Income ~= b.Income then
			return a.Income > b.Income
		end
		return a.Id < b.Id
	end)
	return pool
end

local function describe(b)
	return string.format(
		"<b>%s</b> [%s] • %s/s%s",
		Theme.Escape(b.Name),
		Theme.Escape(b.Mutation),
		Theme.Money(b.Income),
		b.Indexed and "" or "  📖"
	)
end

function BrainrotTab.Init(window, Notify, Remotes)
	local tab = window:AddTab("💎 Brainrot")
	local priority = 1
	local state
	local render

	tab:Section("Prioridade")
	tab:Selector("O que priorizar?", PRIORITIES, 1, function(i)
		priority = i
		render()
	end)

	tab:Section("Melhores do momento")
	local summary = tab:Label("Aguardando dados...")

	tab:Section("Ranking da prioridade ativa")
	local ranking = tab:Label("-")

	tab:Section("Ações")
	tab:Button("📖 Registrar o recomendado na Index", function()
		if not state then
			return
		end
		local top = ranked(state.Brainrots, priority)[1]
		if not top then
			Notify.Push("Brainrot", "Nada encontrado para essa prioridade.", "warning")
		elseif top.Indexed then
			Notify.Push("Index", top.Name .. " [" .. top.Mutation .. "] já está na Index.", "info")
		else
			Remotes.Action:FireServer("RegisterIndex", top.Id)
		end
	end)
	tab:Button("📚 Registrar todos na Index", function()
		Remotes.Action:FireServer("RegisterAll")
	end)
	tab:Label("📖 = combinação (brainrot + mutação) ainda não registrada na Index.")

	render = function()
		if not state then
			return
		end
		local list = state.Brainrots
		if #list == 0 then
			summary.Set("Você não tem brainrots.")
			ranking.Set("-")
			return
		end
		local a = ranked(list, 1)[1]
		local b = ranked(list, 2)[1]
		local c = ranked(list, 3)[1]
		summary.Set(string.format(
			"💰 <b>Mais $/s:</b> %s\n✨ <b>Melhor mutação:</b> %s\n📖 <b>Fora da Index:</b> %s",
			describe(a),
			describe(b),
			c and describe(c) or "nenhum — Index completa!"
		))
		local top = ranked(list, priority)
		local lines = {}
		for i = 1, math.min(5, #top) do
			lines[i] = string.format("%d. %s", i, describe(top[i]))
		end
		ranking.Set(#lines > 0 and table.concat(lines, "\n") or "Nenhum brainrot nessa categoria.")
	end

	return {
		OnState = function(s)
			state = s
			render()
		end,
	}
end

return BrainrotTab


==================================================================
ARQUIVO: 13_AutomationTab.lua
==================================================================
-- LOCAL: StarterPlayerScripts > xXHub (LocalScript) > AutomationTab (ModuleScript)
-- Automatiza ações PERMITIDAS do seu jogo. Toda ação é validada pelo SERVIDOR (cooldowns/regras).
local Theme = require(script.Parent.Theme)

local AutomationTab = {}

function AutomationTab.Init(window, Notify, Remotes)
	local tab = window:AddTab("⚡ Automação")
	local state
	local cfg = {
		AutoCollect = false,
		CollectEvery = 5,
		AutoBuy = false,
		Reserve = 500,
		AutoIndex = false,
		Opportunities = true,
		PendingAlert = 1000,
	}
	local flags = { Afford = false, Pending = false, Index = false }

	tab:Section("Monitor de coleta")
	local monitor = tab:Label("Aguardando servidor...")

	tab:Section("Atalhos")
	tab:Button("💵 Coletar agora", function()
		Remotes.Action:FireServer("Collect")
	end)
	tab:Button("🧬 Comprar brainrot", function()
		Remotes.Action:FireServer("Buy")
	end)
	tab:Button("🏠 Ir para a base", function()
		Remotes.Action:FireServer("Teleport")
	end)
	tab:Button("📚 Registrar todos na Index", function()
		Remotes.Action:FireServer("RegisterAll")
	end)
	tab:Button("🔒 Travar / destravar base", function()
		Remotes.Action:FireServer("ToggleLock")
	end)

	tab:Section("Automação")
	tab:Toggle("Auto-coletar", false, function(v)
		cfg.AutoCollect = v
	end)
	tab:Slider("Intervalo de coleta", 2, 30, 5, function(v)
		cfg.CollectEvery = v
	end, "s")
	tab:Toggle("Auto-comprar brainrot", false, function(v)
		cfg.AutoBuy = v
	end)
	tab:Slider("Reserva mínima de dinheiro", 0, 5000, 500, function(v)
		cfg.Reserve = v
	end, "")
	tab:Toggle("Auto-registrar na Index", false, function(v)
		cfg.AutoIndex = v
	end)

	tab:Section("Alertas de oportunidade")
	tab:Toggle("Avisar oportunidades", true, function(v)
		cfg.Opportunities = v
	end)
	tab:Slider("Avisar quando pendente ≥", 100, 5000, 1000, function(v)
		cfg.PendingAlert = v
	end, "")

	local function unindexedCount()
		local n = 0
		for _, b in ipairs(state.Brainrots) do
			if not b.Indexed then
				n += 1
			end
		end
		return n
	end

	local function checkOpportunities()
		if not cfg.Opportunities then
			return
		end
		local canBuy = state.Cash >= state.BuyCost and #state.Brainrots < state.Capacity
		if canBuy and not flags.Afford then
			flags.Afford = true
			Notify.Push("💡 Oportunidade", "Você pode comprar um novo brainrot!", "info")
		elseif not canBuy then
			flags.Afford = false
		end

		local pendingHigh = state.Pending >= cfg.PendingAlert
		if pendingHigh and not flags.Pending then
			flags.Pending = true
			Notify.Push("💡 Oportunidade", "Pendente: " .. Theme.Money(state.Pending) .. " — hora de coletar.", "info")
		elseif not pendingHigh then
			flags.Pending = false
		end

		local hasUnindexed = unindexedCount() > 0
		if hasUnindexed and not flags.Index then
			flags.Index = true
			Notify.Push("💡 Oportunidade", "Há brainrots que ainda não estão na Index.", "info")
		elseif not hasUnindexed then
			flags.Index = false
		end
	end

	-- Loop de automação
	task.spawn(function()
		local lastCollect, lastBuy = 0, 0
		while true do
			task.wait(0.5)
			if state then
				local now = os.clock()
				if cfg.AutoCollect and state.Pending > 0 and now - lastCollect >= cfg.CollectEvery then
					lastCollect = now
					Remotes.Action:FireServer("Collect", true) -- true = silencioso
				end
				if
					cfg.AutoBuy
					and now - lastBuy >= 1
					and state.Cash - state.BuyCost >= cfg.Reserve
					and #state.Brainrots < state.Capacity
				then
					lastBuy = now
					Remotes.Action:FireServer("Buy")
				end
				if cfg.AutoIndex then
					for _, b in ipairs(state.Brainrots) do
						if not b.Indexed then
							Remotes.Action:FireServer("RegisterIndex", b.Id)
							break
						end
					end
				end
			end
		end
	end)

	return {
		OnState = function(s)
			state = s
			monitor.Set(string.format(
				"💵 <b>Dinheiro:</b> %s\n⏳ <b>Pendente:</b> %s\n📈 <b>Renda:</b> %s/s\n🧠 <b>Brainrots:</b> %d/%d\n📦 <b>Total coletado:</b> %s",
				Theme.Money(s.Cash),
				Theme.Money(s.Pending),
				Theme.Money(s.IncomePerSecond),
				#s.Brainrots,
				s.Capacity,
				Theme.Money(s.TotalCollected)
			))
			checkOpportunities()
		end,
	}
end

return AutomationTab


==================================================================
ARQUIVO: 14_xXHub.client.lua
==================================================================
-- LOCAL: StarterPlayer > StarterPlayerScripts > xXHub (LocalScript)
-- Filhos (ModuleScripts): Theme, Notify, Window, PlayerTab, DefenseTab, BrainrotTab, AutomationTab
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local Shared = ReplicatedStorage:WaitForChild("HubShared")
local Config = require(Shared:WaitForChild("Config"))
local Remotes = require(Shared:WaitForChild("Remotes"))

local Notify = require(script:WaitForChild("Notify"))
local Window = require(script:WaitForChild("Window"))
local PlayerTab = require(script:WaitForChild("PlayerTab"))
local DefenseTab = require(script:WaitForChild("DefenseTab"))
local BrainrotTab = require(script:WaitForChild("BrainrotTab"))
local AutomationTab = require(script:WaitForChild("AutomationTab"))

local old = playerGui:FindFirstChild("xXHub")
if old then
	old:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "xXHub"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 100
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = playerGui

Notify.Init(gui)
local window = Window.new(gui, Config.HubName)

local handlers = {
	PlayerTab.Init(window, Notify),
	DefenseTab.Init(window, Notify, Remotes),
	BrainrotTab.Init(window, Notify, Remotes),
	AutomationTab.Init(window, Notify, Remotes),
}

local settings = window:AddTab("⚙️ Config")
settings:Section("Interface")
settings:Toggle("Notificações", true, function(v)
	Notify.Enabled = v
end)
settings:Button("Centralizar janela", function()
	window:Center()
end)
settings:Button("Minimizar painel", function()
	window:SetVisible(false)
end)
settings:Label("Toque no botão <b>xX</b> para abrir/fechar. No PC: <b>RightShift</b>. Arraste pela barra de título.")

Remotes.State.OnClientEvent:Connect(function(state)
	for _, handler in ipairs(handlers) do
		if handler.OnState then
			local ok, err = pcall(handler.OnState, state)
			if not ok then
				warn("[xX_Xx Hub] OnState: " .. tostring(err))
			end
		end
	end
end)

Remotes.Notify.OnClientEvent:Connect(function(title, text, kind)
	if typeof(title) == "string" and typeof(text) == "string" then
		Notify.Push(title, text, kind)
	end
end)

UserInputService.InputBegan:Connect(function(input, processed)
	if not processed and input.KeyCode == Enum.KeyCode.RightShift then
		window:SetVisible(not window.Visible)
	end
end)

Notify.Push("🟢 " .. Config.HubName, "Painel carregado com sucesso.", "success")


