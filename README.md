-- HUDEditorClient_Mobile.lua
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer
				
local UIRequest = ReplicatedStorage:WaitForChild("UISettingsRequest")
local UISave = ReplicatedStorage:WaitForChild("UISettingsSave")

-- helper clamp
local function clamp(v, a, b) return math.max(a, math.min(b, v)) end

-- create HUD ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MobileHUD"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

local hudFrame = Instance.new("Frame")
hudFrame.Name = "HudRoot"
hudFrame.Size = UDim2.new(1,0,1,0)
hudFrame.BackgroundTransparency = 1
hudFrame.Parent = screenGui

-- Sample buttons
local function makeButton(name, text)
    local b = Instance.new("ImageButton")
    b.Name = name
    b.AnchorPoint = Vector2.new(0.5,0.5)
    b.Size = UDim2.new(0.12,0,0.08,0)
    b.Position = UDim2.new(0.5,0,0.9,0)
    b.BackgroundColor3 = Color3.fromRGB(35,35,35)
    b.BackgroundTransparency = 0.2
    b.Parent = hudFrame

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1,0,1,0)
    lbl.BackgroundTransparency = 1
    lbl.TextColor3 = Color3.new(1,1,1)
    lbl.Text = text
    lbl.Parent = b

    return b
end

local playBtn = makeButton("PlayButton", "Play")
local menuBtn = makeButton("MenuButton", "Menu")

-- Editor Panel
local panel = Instance.new("Frame")
panel.Name = "EditorPanel"
panel.AnchorPoint = Vector2.new(1,0)
panel.Size = UDim2.new(0,160,0,120)
panel.Position = UDim2.new(1,-10,0,10)
panel.BackgroundColor3 = Color3.fromRGB(25,25,25)
panel.BackgroundTransparency = 0.2
panel.Parent = hudFrame

local function makePanelButton(text, posY)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1,-10,0,28)
    b.Position = UDim2.new(0,5,0,posY)
    b.BackgroundColor3 = Color3.fromRGB(45,45,45)
    b.Text = text
    b.Parent = panel
    return b
end

local editBtn = makePanelButton("Enter Edit Mode", 5)
local saveBtn = makePanelButton("Save Layout", 38)
local resetBtn = makePanelButton("Reset Default", 71)

-- Editing state
local editing = false
local selected = nil
local dragging = false
local resizing = false
local dragOffset = Vector2.new()

-- Selection visual
local selectionRect = Instance.new("Frame")
selectionRect.Name = "SelectionRect"
selectionRect.BorderColor3 = Color3.new(1,1,0)
selectionRect.BackgroundTransparency = 1
selectionRect.ZIndex = 10
selectionRect.Parent = hudFrame
selectionRect.Visible = false

local function updateSelectionRect(target)
    if not target then
        selectionRect.Visible = false
        return
    end
    selectionRect.Visible = true
    selectionRect.Size = target.Size
    selectionRect.Position = target.Position
    selectionRect.AnchorPoint = target.AnchorPoint
end

local function setEditing(state)
    editing = state
    editBtn.Text = editing and "Exit Edit Mode" or "Enter Edit Mode"
    if not editing then
        selected = nil
        updateSelectionRect(nil)
    end
end

editBtn.Activated:Connect(function()
    setEditing(not editing)
end)

-- Apply saved settings
local function applySettings(settings)
    local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1920,1080)
    local function applyTo(btn, key)
        local data = settings.buttons[key]
        if not data then return end
        btn.AnchorPoint = Vector2.new(0.5,0.5)
        btn.Position = UDim2.new(data.x,0,data.y,0)
        btn.Size = UDim2.new(data.sx,0,data.sy,0)
    end
    applyTo(playBtn,"play")
    applyTo(menuBtn,"menu")
end

local success, settings = pcall(function() return UIRequest:InvokeServer() end)
if success and type(settings) == "table" then
    applySettings(settings)
end

-- Helpers percent conversion
local function toPercent(guiObject)
    local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1920,1080)
    local absPos = guiObject.AbsolutePosition + guiObject.AbsoluteSize/2
    return { x = clamp(absPos.X/viewport.X,0,1), y = clamp(absPos.Y/viewport.Y,0,1) }
end
local function sizeToPercent(guiObject)
    local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1920,1080)
    local s = guiObject.AbsoluteSize
    return { sx = clamp(s.X/viewport.X,0.05,0.45), sy = clamp(s.Y/viewport.Y,0.03,0.45) }
end

-- Input handling (touch only)
local function beginDrag(guiObject, input)
    dragging = true
    selected = guiObject
    updateSelectionRect(selected)
    local center = selected.AbsolutePosition + selected.AbsoluteSize/2
    dragOffset = input.Position - center
    input.Changed:Connect(function()
        if input.UserInputState == Enum.UserInputState.Ended then
            dragging = false
            selected = nil
        end
    end)
end

local function onInputBegan(guiObject, input)
    if not editing or input.UserInputType ~= Enum.UserInputType.Touch then return end
    local abs = guiObject.AbsolutePosition
    local size = guiObject.AbsoluteSize
    local pos = input.Position
    local br = abs + size
    local dx, dy = math.abs(pos.X-br.X), math.abs(pos.Y-br.Y)
    if dx <= 30 and dy <= 30 then
        resizing = true
        selected = guiObject
    else
        beginDrag(guiObject, input)
    end
end

local function attachInteractive(btn)
    btn.InputBegan:Connect(function(input)
        onInputBegan(btn,input)
    end)
end

attachInteractive(playBtn)
attachInteractive(menuBtn)

-- Update drag/resize
UIS.InputChanged:Connect(function(input,gameProcessed)
    if not editing or not selected or input.UserInputType ~= Enum.UserInputType.Touch then return end
    local pos = input.Position
    local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1920,1080)
    if dragging then
        local center = pos - dragOffset
        selected.Position = UDim2.new(clamp(center.X/viewport.X,0.05,0.95),0,clamp(center.Y/viewport.Y,0.05,0.95),0)
        updateSelectionRect(selected)
    elseif resizing then
        local center = selected.AbsolutePosition + selected.AbsoluteSize/2
        local newSize = Vector2.new(math.abs(pos.X-(center.X-selected.AbsoluteSize.X/2))*2, math.abs(pos.Y-(center.Y-selected.AbsoluteSize.Y/2))*2)
        selected.Size = UDim2.new(clamp(newSize.X/viewport.X,0.05,0.45),0,clamp(newSize.Y/viewport.Y,0.03,0.45),0)
        updateSelectionRect(selected)
    end
end)

-- Save layout
saveBtn.Activated:Connect(function()
    local data = { buttons = {} }
    local p,s = toPercent(playBtn), sizeToPercent(playBtn)
    data.buttons.play = { x=p.x, y=p.y, sx=s.sx, sy=s.sy }
    local p2,s2 = toPercent(menuBtn), sizeToPercent(menuBtn)
    data.buttons.menu = { x=p2.x, y=p2.y, sx=s2.sx, sy=s2.sy }
    pcall(function() UISave:FireServer(data) end)
end)

-- Reset default
resetBtn.Activated:Connect(function()
    local default = {
        buttons = {
            play = { x=0.5,y=0.85,sx=0.12,sy=0.08 },
            menu = { x=0.12,y=0.9,sx=0.12,sy=0.08 },
        }
    }
    applySettings(default)
end)

-- Keep selection rect synced
RunService.RenderStepped:Connect(function()
    if selected then updateSelectionRect(selected) end
end)

-- Original actions placeholder
playBtn.Activated:Connect(function()
    if editing then return end
    print("Play action")
end)
menuBtn.Activated:Connect(function()
    if editing then return end
    print("Menu action")
end)	
