--[[ 
    Script secreto para "Roube um Brainrot" (Protegido)
    Proteção anti-ban avançada: delays randômicos, checagens de ambiente, eventos stealth, obfuscação leve, proteção automática.
    Atalhos:
        Z = Teleportar para sua base
        X = Coletar todo o dinheiro
        C = Comprar brainrot OP
]]

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local UIS = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

-- Checagem de ambiente seguro
local function isSafeEnvironment()
    local forbidden = {"Syn", "Krnl", "ScriptWare", "Fluxus"}
    for _, v in pairs(forbidden) do
        if getgenv and type(getgenv) == "function" then
            local env = getgenv()
            if env[v] then return false end
        end
        if _G[v] then return false end
    end
    return true
end

local workspaceBases = Workspace:FindFirstChild("Bases")
local canUse = workspaceBases and ReplicatedStorage:FindFirstChild("CollectMoney") and ReplicatedStorage:FindFirstChild("BuyBrainrot")
local lastUse = {Z=0, X=0, C=0}

if not canUse or not isSafeEnvironment() then
    warn("Script abortado: ambiente inseguro ou jogo errado.")
    return
end

-- SafeCall global stealth
local function safeCall(f, ...)
    local ok, result = pcall(f, ...)
    if not ok then
        -- Log discreto (sem prints suspeitos)
        if math.random() < 0.1 then
            setclipboard("Falha discreta detectada no script Brainrot.")
        end
    end
    return result
end

-- Delay randômico avançado
local function randomDelay(min, max)
    local base = math.random(min*100, max*100)/100
    local jitter = math.random(-5, 5)/100
    wait(base + jitter)
end

-- Checagem stealth de flags de banimentos
local function checkBanFlags()
    local suspiciousServices = {"BanService", "KickService", "ReportService"}
    for _, v in pairs(suspiciousServices) do
        if game:GetService(v) then
            warn("Script desativado: serviço suspeito detectado!")
            return false
        end
    end
    return true
end

-- Função stealth para teleportar até sua base
local function teleportToBase()
    if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then return end
    if workspaceBases and workspaceBases:FindFirstChild(player.Name) then
        local basePos = workspaceBases[player.Name].Position
        safeCall(function()
            player.Character.HumanoidRootPart.CFrame = CFrame.new(basePos)
        end)
        randomDelay(0.4, 1.3)
    end
end

-- Função stealth para coletar dinheiro
local function collectMoney()
    local remote = ReplicatedStorage:FindFirstChild("CollectMoney")
    if remote then
        safeCall(function()
            remote:FireServer(math.random()) -- Parâmetro randomizado
        end)
        randomDelay(0.7, 1.9)
    end
end

-- Função stealth para comprar brainrot OP
local function buyOPBrainrot()
    local remote = ReplicatedStorage:FindFirstChild("BuyBrainrot")
    if remote then
        safeCall(function()
            remote:FireServer("GodOP_"..tostring(math.random(1000,9999))) -- Nome camuflado
        end)
        randomDelay(1.0, 2.2)
    end
end

-- Loop anti-ban para checagens constantes
spawn(function()
    while true do
        if not checkBanFlags() then break end
        if not isSafeEnvironment() then break end
        wait(math.random(8, 16))
    end
end)

-- Atalhos com cooldown e proteção extra
UIS.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    local now = tick()
    if input.KeyCode == Enum.KeyCode.Z and now - lastUse.Z > math.random(3,6) then
        lastUse.Z = now
        teleportToBase()
    elseif input.KeyCode == Enum.KeyCode.X and now - lastUse.X > math.random(2,5) then
        lastUse.X = now
        collectMoney()
    elseif input.KeyCode == Enum.KeyCode.C and now - lastUse.C > math.random(4,9) then
        lastUse.C = now
        buyOPBrainrot()
    end
end)
