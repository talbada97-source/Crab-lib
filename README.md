# Crab-lib

--// Serviços
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- Remove duplicado
if PlayerGui:FindFirstChild("CustomHub") then
    PlayerGui.CustomHub:Destroy()
end

--// ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "CustomHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = PlayerGui

--// BOTÃO 🗿
local OpenButton = Instance.new("TextButton",ScreenGui)
OpenButton.Size = UDim2.fromOffset(60,60)
OpenButton.Position = UDim2.fromScale(0.02,0.4)
OpenButton.Text = "🗿"
OpenButton.TextScaled = true
OpenButton.BackgroundColor3 = Color3.fromRGB(35,35,35)
OpenButton.TextColor3 = Color3.new(1,1,1)
OpenButton.Active = true
OpenButton.Draggable = true
Instance.new("UICorner",OpenButton).CornerRadius = UDim.new(0.35,0)

--// JANELA
local Main = Instance.new("Frame",ScreenGui)
Main.Size = UDim2.fromOffset(520,360)
Main.Position = UDim2.fromScale(0.5,0.5)
Main.AnchorPoint = Vector2.new(0.5,0.5)
Main.BackgroundColor3 = Color3.fromRGB(20,20,20)
Main.Visible = false
Main.Active = true
Instance.new("UICorner",Main).CornerRadius = UDim.new(0,16)

-- Drag janela
do
    local drag, startPos, start
    Main.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then
            drag = true
            start = i.Position
            startPos = Main.Position
        end
    end)
    UIS.InputChanged:Connect(function(i)
        if drag and i.UserInputType == Enum.UserInputType.MouseMovement then
            local delta = i.Position - start
            Main.Position = startPos + UDim2.fromOffset(delta.X,delta.Y)
        end
    end)
    UIS.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then
            drag = false
        end
    end)
end

OpenButton.MouseButton1Click:Connect(function()
    Main.Visible = not Main.Visible
end)

--// TABS
local Tabs = Instance.new("Frame",Main)
Tabs.Size = UDim2.fromOffset(120,360)
Tabs.BackgroundColor3 = Color3.fromRGB(25,25,25)
local TabsLayout = Instance.new("UIListLayout",Tabs)
TabsLayout.Padding = UDim.new(0,6)

--// PAGES
local Pages = Instance.new("Frame",Main)
Pages.Position = UDim2.fromOffset(130,10)
Pages.Size = UDim2.fromOffset(380,340)
Pages.BackgroundTransparency = 1

local function CreateTab(name)
    local Btn = Instance.new("TextButton",Tabs)
    Btn.Size = UDim2.fromOffset(110,40)
    Btn.Text = name
    Btn.BackgroundColor3 = Color3.fromRGB(40,40,40)
    Btn.TextColor3 = Color3.new(1,1,1)

    local Page = Instance.new("Frame",Pages)
    Page.Size = UDim2.fromScale(1,1)
    Page.Visible = false
    Page.BackgroundTransparency = 1
    local Layout = Instance.new("UIListLayout",Page)
    Layout.Padding = UDim.new(0,8)

    Btn.MouseButton1Click:Connect(function()
        for _,v in pairs(Pages:GetChildren()) do
            if v:IsA("Frame") then v.Visible = false end
        end
        Page.Visible = true
    end)

    return Page
end

--// COMPONENTES
local function CreateButton(p,t,cb)
    local b = Instance.new("TextButton",p)
    b.Size = UDim2.fromOffset(360,40)
    b.Text = t
    b.BackgroundColor3 = Color3.fromRGB(45,45,45)
    b.TextColor3 = Color3.new(1,1,1)
    b.MouseButton1Click:Connect(cb)
end

local function CreateToggle(p,t,cb)
    local s=false
    local b=Instance.new("TextButton",p)
    b.Size=UDim2.fromOffset(360,40)
    b.BackgroundColor3=Color3.fromRGB(50,50,50)
    b.TextColor3=Color3.new(1,1,1)
    b.Text=t.." [OFF]"
    b.MouseButton1Click:Connect(function()
        s=not s
        b.Text=t.." ["..(s and "ON" or "OFF").."]"
        cb(s)
    end)
end

local function CreateSlider(p,text,min,max,cb)
    local f=Instance.new("Frame",p)
    f.Size=UDim2.fromOffset(360,55)
    f.BackgroundTransparency=1

    local l=Instance.new("TextLabel",f)
    l.Size=UDim2.fromOffset(360,20)
    l.BackgroundTransparency=1
    l.TextColor3=Color3.new(1,1,1)
    l.Text=text..": "..min

    local bar=Instance.new("Frame",f)
    bar.Position=UDim2.fromOffset(0,25)
    bar.Size=UDim2.fromOffset(360,12)
    bar.BackgroundColor3=Color3.fromRGB(60,60,60)
    Instance.new("UICorner",bar).CornerRadius=UDim.new(1,0)

    local fill=Instance.new("Frame",bar)
    fill.Size=UDim2.fromScale(0,1)
    fill.BackgroundColor3=Color3.fromRGB(0,170,255)
    Instance.new("UICorner",fill).CornerRadius=UDim.new(1,0)

    local drag=false
    local function update(pos)
        local pct=math.clamp((pos.X-bar.AbsolutePosition.X)/bar.AbsoluteSize.X,0,1)
        fill.Size=UDim2.fromScale(pct,1)
        local v=math.floor(min+(max-min)*pct)
        l.Text=text..": "..v
        cb(v)
    end

    bar.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
            drag=true
            fill.BackgroundColor3=Color3.fromRGB(0,200,255)
            update(i.Position)
        end
    end)

    UIS.InputChanged:Connect(function(i)
        if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
            update(i.Position)
        end
    end)

    UIS.InputEnded:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
            drag=false
            fill.BackgroundColor3=Color3.fromRGB(0,170,255)
        end
    end)
end

--// DROPDOWN
local function CreateDropdown(p,text,list,cb)
    local open=false
    local box=Instance.new("Frame",p)
    box.Size=UDim2.fromOffset(360,40)
    box.BackgroundColor3=Color3.fromRGB(45,45,45)

    local btn=Instance.new("TextButton",box)
    btn.Size=UDim2.fromScale(1,1)
    btn.Text=text
    btn.BackgroundTransparency=1
    btn.TextColor3=Color3.new(1,1,1)

    local options=Instance.new("Frame",p)
    options.Size=UDim2.fromOffset(360,#list*35)
    options.BackgroundColor3=Color3.fromRGB(35,35,35)
    options.Visible=false

    local layout=Instance.new("UIListLayout",options)

    for _,v in ipairs(list) do
        local o=Instance.new("TextButton",options)
        o.Size=UDim2.fromOffset(360,35)
        o.Text=v
        o.BackgroundTransparency=1
        o.TextColor3=Color3.new(1,1,1)
        o.MouseButton1Click:Connect(function()
            btn.Text=text..": "..v
            options.Visible=false
            open=false
            cb(v)
        end)
    end

    btn.MouseButton1Click:Connect(function()
        open=not open
        options.Visible=open
    end)
end

--// EXEMPLO
local Tab = CreateTab("Main")
Tab.Visible=true

CreateSlider(Tab,"Velocidade",0,100,function(v) print(v) end)
CreateDropdown(Tab,"Selecionar",{ "Opção 1","Opção 2","Opção 3" },function(v) print(v) end)
CreateToggle(Tab,"Toggle",function(v) print(v) end)
CreateButton(Tab,"Botão",function() print("Clicou") end)
