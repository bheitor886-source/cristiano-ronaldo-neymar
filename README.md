# cristiano-ronaldo-neymar# Create v3 ZIP with Admin Panel Tabs (Abas)

import zipfile, os, textwrap

base_path = "/mnt/data/Itachi_Menu_Final_v3"
os.makedirs(base_path, exist_ok=True)

files = {
    "script.lua": """
-- Script Principal
local KeySystem = loadstring(game:HttpGet("SEU_LINK/key_system.lua"))()
local UI = loadstring(game:HttpGet("SEU_LINK/ui.lua"))()

if not KeySystem:Validate() then
    UI:ShowKeyWindow(KeySystem)
else
    UI:ShowMainMenu(KeySystem:IsVIP())
end
""",
    "key_system.lua": """
local KeySystem = {}
local HttpService = game:GetService("HttpService")

local NORMAL_KEY = "NORMAL-123"
local VIP_KEY = "VIP-999"
local FILE = "itachi_key.json"
local DAY = 86400

local function save(data)
    writefile(FILE, HttpService:JSONEncode(data))
end

local function load()
    if isfile(FILE) then
        return HttpService:JSONDecode(readfile(FILE))
    end
end

function KeySystem:Validate()
    local d = load()
    if not d then return false end
    if d.vip then return true end
    return os.time() < (d.expire or 0)
end

function KeySystem:Submit(key)
    if key == VIP_KEY then
        save({vip=true})
        return true,"VIP ativado"
    elseif key == NORMAL_KEY then
        save({vip=false,expire=os.time()+DAY})
        return true,"Key normal 24h"
    end
    return false,"Key inválida"
end

function KeySystem:IsVIP()
    local d = load()
    return d and d.vip
end

return KeySystem
""",
    "ui.lua": """
local UI = {}

-- 👑 LISTA DE ADMINS (UserId)
local ADMINS = {
    [123456789] = true, -- coloque seu UserId
}

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local function IsAdmin()
    return ADMINS[LocalPlayer.UserId] == true
end

-- 🔑 Tela de Key
function UI:ShowKeyWindow(KeySystem)
    local gui = Instance.new("ScreenGui",game.CoreGui)
    local f = Instance.new("Frame",gui)
    f.Size = UDim2.fromScale(0.35,0.45)
    f.Position = UDim2.fromScale(0.325,0.275)
    f.BackgroundColor3 = Color3.fromRGB(15,15,15)

    local img = Instance.new("ImageLabel",f)
    img.Size = UDim2.fromScale(1,0.45)
    img.Image = "rbxassetid://PUT_ITACHI_IMAGE_ID_HERE"
    img.BackgroundTransparency = 1

    local box = Instance.new("TextBox",f)
    box.PlaceholderText="Digite a key"
    box.Size=UDim2.fromScale(0.8,0.1)
    box.Position=UDim2.fromScale(0.1,0.55)

    local btn=Instance.new("TextButton",f)
    btn.Text="ATIVAR"
    btn.Size=UDim2.fromScale(0.5,0.1)
    btn.Position=UDim2.fromScale(0.25,0.7)

    btn.MouseButton1Click:Connect(function()
        local ok=KeySystem:Submit(box.Text)
        if ok then
            gui:Destroy()
            UI:ShowMainMenu(KeySystem:IsVIP())
        end
    end)
end

-- 📋 Menu Principal
function UI:ShowMainMenu(isVIP)
    local gui=Instance.new("ScreenGui",game.CoreGui)
    local f=Instance.new("Frame",gui)
    f.Size=UDim2.fromScale(0.4,0.5)
    f.Position=UDim2.fromScale(0.3,0.25)
    f.BackgroundColor3=Color3.fromRGB(15,15,15)

    if isVIP and IsAdmin() then
        local admin=Instance.new("TextButton",f)
        admin.Text="👑 PAINEL ADMIN"
        admin.Size=UDim2.fromScale(0.7,0.12)
        admin.Position=UDim2.fromScale(0.15,0.65)
        admin.MouseButton1Click:Connect(function()
            UI:ShowAdminPanelTabs()
        end)
    end
end

-- 👑 PAINEL ADMIN COM ABAS
function UI:ShowAdminPanelTabs()
    local gui=Instance.new("ScreenGui",game.CoreGui)

    local main=Instance.new("Frame",gui)
    main.Size=UDim2.fromScale(0.5,0.55)
    main.Position=UDim2.fromScale(0.25,0.225)
    main.BackgroundColor3=Color3.fromRGB(10,10,10)

    local title=Instance.new("TextLabel",main)
    title.Text="👑 PAINEL ADMIN"
    title.Size=UDim2.fromScale(1,0.12)
    title.TextScaled=true
    title.TextColor3=Color3.fromRGB(255,0,0)
    title.BackgroundTransparency=1

    -- Abas (botões)
    local tabs=Instance.new("Frame",main)
    tabs.Size=UDim2.fromScale(0.25,0.88)
    tabs.Position=UDim2.fromScale(0,0.12)
    tabs.BackgroundColor3=Color3.fromRGB(20,20,20)

    local content=Instance.new("Frame",main)
    content.Size=UDim2.fromScale(0.75,0.88)
    content.Position=UDim2.fromScale(0.25,0.12)
    content.BackgroundColor3=Color3.fromRGB(15,15,15)

    local function makeTab(name, y)
        local b=Instance.new("TextButton",tabs)
        b.Text=name
        b.Size=UDim2.fromScale(0.9,0.12)
        b.Position=UDim2.fromScale(0.05,y)
        b.BackgroundColor3=Color3.fromRGB(120,0,0)
        return b
    end

    local function makePage(text)
        local p=Instance.new("Frame",content)
        p.Size=UDim2.fromScale(1,1)
        p.Visible=false
        local l=Instance.new("TextLabel",p)
        l.Text=text
        l.Size=UDim2.fromScale(1,1)
        l.TextScaled=true
        l.TextColor3=Color3.new(1,1,1)
        l.BackgroundTransparency=1
        return p
    end

    local tab1=makeTab("INFO",0.05)
    local tab2=makeTab("AÇÕES",0.2)
    local tab3=makeTab("CONFIG",0.35)

    local page1=makePage("Admin Info / Status OK")
    local page2=makePage("Ações administrativas (exemplo)")
    local page3=makePage("Configurações (exemplo)")

    local pages={page1,page2,page3}

    local function show(p)
        for _,v in pairs(pages) do v.Visible=false end
        p.Visible=true
    end

    tab1.MouseButton1Click:Connect(function() show(page1) end)
    tab2.MouseButton1Click:Connect(function() show(page2) end)
    tab3.MouseButton1Click:Connect(function() show(page3) end)

    show(page1)

    local close=Instance.new("TextButton",main)
    close.Text="FECHAR"
    close.Size=UDim2.fromScale(0.2,0.08)
    close.Position=UDim2.fromScale(0.78,0.02)
    close.BackgroundColor3=Color3.fromRGB(120,0,0)
    close.MouseButton1Click:Connect(function()
        gui:Destroy()
    end)
end

return UI
""",
    "README.md": """
# 🔥 Itachi Menu (Educacional)

Menu em Lua com:
- Sistema de Key (Normal 24h / VIP permanente)
- Lista de Admin por UserId
- Painel Admin com ABAS (INFO / AÇÕES / CONFIG)
- Tema Itachi (imagem customizável)

## 👑 Admin por UserId
Edite em ui.lua:
```lua
local ADMINS = {
    [SEU_USER_ID] = true,
}
