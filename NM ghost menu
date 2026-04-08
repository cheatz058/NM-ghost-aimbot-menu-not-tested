local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

-- 1. Het Hoofdframe (Xeno Style)
local main = Instance.new("Frame")
main.Name = "XenoGhost"
main.Size = UDim2.new(0, 450, 0, 300)
main.Position = UDim2.new(0.5, -225, 0.5, -150)
main.BackgroundColor3 = Color3.fromRGB(10, 10, 12) -- Ultra donker
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.Parent = script.Parent

-- Voeg een subtiele "Glow" rand toe
local stroke = Instance.new("UIStroke", main)
stroke.Color = Color3.fromRGB(0, 170, 255) -- Xeno Blauw
stroke.Thickness = 1.5
stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

-- 2. Zijbalk (Tabs)
local sidebar = Instance.new("Frame", main)
sidebar.Size = UDim2.new(0, 120, 1, 0)
sidebar.BackgroundColor3 = Color3.fromRGB(15, 15, 18)
sidebar.BorderSizePixel = 0

local layout = Instance.new("UIListLayout", sidebar)
layout.Padding = UDim.new(0, 5)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center

-- 3. Content Area
local content = Instance.new("Frame", main)
content.Size = UDim2.new(1, -130, 1, -10)
content.Position = UDim2.new(0, 125, 0, 5)
content.BackgroundTransparency = 1

-- 4. De "Xeno" Tab Functie
local function addTab(name, icon)
    local tabBtn = Instance.new("TextButton", sidebar)
    tabBtn.Size = UDim2.new(0.9, 0, 0, 35)
    tabBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    tabBtn.Text = name
    tabBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
    tabBtn.Font = Enum.Font.GothamBold
    tabBtn.TextSize = 12
    
    -- Hover animatie
    tabBtn.MouseEnter:Connect(function()
        TweenService:Create(tabBtn, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(0, 170, 255), TextColor3 = Color3.new(1,1,1)}):Play()
    end)
    tabBtn.MouseLeave:Connect(function()
        TweenService:Create(tabBtn, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(20, 20, 25), TextColor3 = Color3.fromRGB(200, 200, 200)}):Play()
    end)
end

-- Voeg de klassieke Xeno tabs toe
addTab("COMBAT", "")
addTab("VISUALS", "")
addTab("MOVEMENT", "")
addTab("SETTINGS", "")

-- 5. Dragging Script (Zodat je het menu kunt verplaatsen)
local dragging, dragInput, dragStart, startPos
main.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
end)
