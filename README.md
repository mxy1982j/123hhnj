if not game:IsLoaded() then
    game.Loaded:Wait()
end

local Players = game:GetService("Players")
local Player = Players.LocalPlayer
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local TweenService = game:GetService("TweenService")

getgenv().AutoFarm = true
getgenv().AutoHop = false 

local Config = {
    FarmY = 38,
    MoveSpeed = 40,
    CropInteractDist = 30,
    CropScanDelay = 1,
    LoadstringScript = [[loadstring(game:HttpGet("https://raw.githubusercontent.com/mxy1982j/123/refs/heads/main/12"))()]]
}

local Character = Player.Character or Player.CharacterAdded:Wait()
local HRP = Character:WaitForChild("HumanoidRootPart", 10)
local Humanoid = Character:WaitForChild("Humanoid", 10)
local CropCache = {}
local LastCacheTime = 0
local NeedsToSell = false
local NoclipConnection = nil

local function AntiKillBrick()
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("TouchTransmitter") then v:Destroy() end
    end
    Workspace.DescendantAdded:Connect(function(v)
        if v:IsA("TouchTransmitter") then task.wait(); v:Destroy() end
    end)
end

local function ToggleAntiFall(enable)
    if not HRP then return end
    local existing = HRP:FindFirstChild("FarmAntiFall")
    if existing then existing:Destroy() end
    
    if enable then
        local bv = Instance.new("BodyVelocity")
        bv.Name = "FarmAntiFall"
        bv.MaxForce = Vector3.new(100000, 100000, 100000)
        bv.Velocity = Vector3.new(0, 0, 0)
        bv.Parent = HRP
    end
end

local function EnableNoclip(enabled)
    if NoclipConnection then NoclipConnection:Disconnect() NoclipConnection = nil end
    ToggleAntiFall(enabled)
    
    if enabled then
        NoclipConnection = RunService.Stepped:Connect(function()
            if Character then
                for _, part in pairs(Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                        part.CanTouch = false  
                    end
                end
            end
        end)
    end
end

local function refreshCache()
    if tick() - LastCacheTime < Config.CropScanDelay then return end
    CropCache = {}
    for _, obj in pairs(Workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") and obj.ObjectText == "稻谷" and obj.ActionText ~= "出售" and obj.Enabled then
            local p = obj.Parent
            if p and p:IsA("BasePart") then table.insert(CropCache, obj) end
        end
    end
    LastCacheTime = tick()
end

local function fastMove(targetPos)
    local dist = (HRP.Position - targetPos).Magnitude
    local timeToMove = dist / Config.MoveSpeed
    if timeToMove < 0.05 then timeToMove = 0.05 end
    local tween = TweenService:Create(HRP, TweenInfo.new(timeToMove, Enum.EasingStyle.Linear), {CFrame = CFrame.new(targetPos)})
    tween:Play()
    return tween
end

local function ServerHop()
    getgenv().AutoFarm = false
    EnableNoclip(false)
    if queue_on_teleport then
        queue_on_teleport(Config.LoadstringScript)
    elseif syn and syn.queue_on_teleport then
        syn.queue_on_teleport(Config.LoadstringScript)
    end
    local Api = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"
    pcall(function()
        local requestFunc = syn and syn.request or http and http.request or http_request or request
        if requestFunc then
            local response = requestFunc({Url = Api, Method = "GET"})
            if response and response.Body then
                local data = HttpService:JSONDecode(response.Body)
                if data and data.data then
                    for _, server in ipairs(data.data) do
                        if type(server) == "table" and server.playing < server.maxPlayers and server.id ~= game.JobId then
                            TeleportService:TeleportToPlaceInstance(game.PlaceId, server.id, Player)
                            task.wait(5)
                        end
                    end
                end
            end
        end
    end)
    task.wait(3)
    pcall(function() TeleportService:Teleport(game.PlaceId, Player) end)
end

local function getNearestCrop()
    refreshCache()
    local nearest = nil
    local minDistance = math.huge
    local hx, hz = HRP.Position.X, HRP.Position.Z
    for i = #CropCache, 1, -1 do
        local obj = CropCache[i]
        if obj and obj.Parent and obj.Enabled then
            local px, pz = obj.Parent.Position.X, obj.Parent.Position.Z
            local dist = math.sqrt((hx - px)^2 + (hz - pz)^2)
            if dist < minDistance then
                minDistance = dist
                nearest = obj
            end
        else
            table.remove(CropCache, i)
        end
    end
    return nearest
end

local function DoFarming()
    local prompt = getNeare
