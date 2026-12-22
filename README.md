local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")
local VirtualInputManager = pcall(function() return game:GetService("VirtualInputManager") end) and game:GetService("VirtualInputManager") or nil
local player = Players.LocalPlayer

local DEBUG_PROMPTS = false
local E_SPAM_COUNT = 6
local E_SPAM_DELAY = 0.08
local FALLBACK_CAMPFIRE_RADIUS = 45

-- Evitar duplicados
if CoreGui:FindFirstChild("FarmGui") then
    CoreGui.FarmGui:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FarmGui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = CoreGui

local autoChests = false
local collectDropsActive = false
local scriptActive = true
local isMinimized = false

-- ========================
-- Lógica del juego (tuya)
-- ========================
local function getRootPart()
    local character = player.Character
    if not character then return nil end
    return character:FindFirstChild("HumanoidRootPart")
end

local function getPivotCFrame(obj)
    if not obj then return nil end
    if obj:IsA("BasePart") then
        return obj.CFrame
    elseif obj:IsA("Model") then
        return obj:GetPivot()
    end
    local part = obj:FindFirstChildWhichIsA("BasePart", true)
    return part and part.CFrame or nil
end

local function getCampfireTarget()
    local structures = workspace:FindFirstChild("Structures")
    local campfire = structures and structures:FindFirstChild("Campfire")
    return campfire and campfire:FindFirstChild("campfire-wood-fantasy")
end

local function getCampfireRadiusInfo()
    local ring = workspace:FindFirstChild("CampfireRadiusRing")
    if ring then
        if ring:IsA("BasePart") then
            local radius = math.max(ring.Size.X, ring.Size.Z) * 0.5
            if radius > 0 then
                return ring.Position, radius
            end
        elseif ring:IsA("Model") then
            local cf, size = ring:GetBoundingBox()
            local radius = math.max(size.X, size.Z) * 0.5
            if radius > 0 then
                return cf.Position, radius
            end
        else
            local part = ring:FindFirstChildWhichIsA("BasePart", true)
            if part then
                local radius = math.max(part.Size.X, part.Size.Z) * 0.5
                if radius > 0 then
                    return part.Position, radius
                end
            end
        end
    end

    local campfire = getCampfireTarget()
    local cf = campfire and getPivotCFrame(campfire)
    if cf then
        return cf.Position, FALLBACK_CAMPFIRE_RADIUS
    end

    return nil, nil
end

local function isInsideCampfireRadius(position)
    if not position then return false end
    local center, radius = getCampfireRadiusInfo()
    if not center or not radius then return false end

    local flatPos = Vector3.new(position.X, 0, position.Z)
    local flatCenter = Vector3.new(center.X, 0, center.Z)
    return (flatPos - flatCenter).Magnitude <= radius
end

local function tpToCampfire()
    local rootPart = getRootPart()
    if not rootPart then return end

    local target = getCampfireTarget()
    if target then
        local cf = getPivotCFrame(target)
        if cf then
            rootPart.CFrame = cf + Vector3.new(0, 5, 0)
        end
    end
end

local function tpToRandomKid()
    local rootPart = getRootPart()
    if not rootPart then return end

    local kidsFolder = workspace:FindFirstChild("Kids")
    if not kidsFolder then return end

    local torsos = {}
    for _, kid in ipairs(kidsFolder:GetChildren()) do
        local torso = kid:FindFirstChild("Torso") or kid:FindFirstChild("HumanoidRootPart")
        if torso and torso:IsA("BasePart") then
            table.insert(torsos, torso)
        end
    end

    if #torsos > 0 then
        local randomTorso = torsos[math.random(1, #torsos)]
        rootPart.CFrame = randomTorso.CFrame + Vector3.new(0, 3, 0)
    end
end

local function pressKeyE(holdTime)
    local dur = holdTime or 0.04
    if type(keypress) == "function" and type(keyrelease) == "function" then
        pcall(keypress, Enum.KeyCode.E)
        task.wait(dur)
        pcall(keyrelease, Enum.KeyCode.E)
        return true
    elseif VirtualInputManager then
        pcall(function()
            VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.E, false, game)
        end)
        task.wait(dur)
        pcall(function()
            VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.E, false, game)
        end)
        return true
    end
    return false
end

local function firePrompt(obj)
    if type(fireproximityprompt) ~= "function" then return end

    if obj:IsA("ProximityPrompt") and obj.Enabled then
        obj.HoldDuration = 0
        pcall(fireproximityprompt, obj)
    end

    for _, prompt in ipairs(obj:GetDescendants()) do
        if prompt:IsA("ProximityPrompt") and prompt.Enabled then
            prompt.HoldDuration = 0
            pcall(fireproximityprompt, prompt)
        end
    end
end

local function getPromptsNear(position, maxDist)
    local found = {}
    for _, desc in ipairs(workspace:GetDescendants()) do
        if desc:IsA("ProximityPrompt") and desc.Enabled then
            local cf = getPivotCFrame(desc.Parent)
            if cf and (position - cf.Position).Magnitude <= maxDist then
                table.insert(found, desc)
            end
        end
    end
    return found
end

local function triggerPromptsNear(position, maxDist, keywordFilter, label, doPressE)
    local prompts = getPromptsNear(position, maxDist)
    local count = 0

    for _, prompt in ipairs(prompts) do
        local text = (tostring(prompt.ActionText) .. " " .. tostring(prompt.ObjectText)):lower()
        local matches = true
        if keywordFilter then
            matches = false
            for _, kw in ipairs(keywordFilter) do
                if text:find(kw, 1, true) then
                    matches = true
                    break
                end
            end
        end

        if matches then
            if DEBUG_PROMPTS then
                print(string.format("[%s] %s | Action=%s | Object=%s",
                    label or "PROMPT", prompt:GetFullName(), prompt.ActionText, prompt.ObjectText))
            end
            prompt.HoldDuration = 0
            if type(fireproximityprompt) == "function" then
                pcall(fireproximityprompt, prompt)
            end
            count += 1
        end
    end

    if doPressE then
        pressKeyE(0.04)
    end

    return count
end

local function spamEOnCurrentSpot(targetObj, times, delayTime, shouldStop)
    for _ = 1, times do
        if shouldStop and shouldStop() then break end
        if targetObj and targetObj.Parent then
            firePrompt(targetObj)
        end
        local rootPart = getRootPart()
        if rootPart then
            triggerPromptsNear(rootPart.Position, 16, nil, "SPAM-E", false)
        end
        pressKeyE(0.03)
        task.wait(delayTime or 0.08)
    end
end

local function dropAtCampfire()
    local rootPart = getRootPart()
    if not rootPart then return end

    local dropped = triggerPromptsNear(rootPart.Position, 22, {
        "drop", "place", "put", "deposit", "store", "soltar", "dejar", "poner"
    }, "DROP", true)

    if dropped == 0 then
        task.wait(0.2)
        spamEOnCurrentSpot(nil, 4, 0.1, function() return not scriptActive end)
    end
end

local function collectDroppedItemsByVisit(respectAutoChests)
    local droppedFolder = workspace:FindFirstChild("DroppedItems")
    if not droppedFolder then
        print("No se encontró workspace.DroppedItems")
        return 0
    end

    local items = droppedFolder:GetChildren()
    local visited = 0

    local function shouldStop()
        if not scriptActive then return true end
        if respectAutoChests then
            return not autoChests
        end
        return not collectDropsActive
    end

    for _, item in ipairs(items) do
        if shouldStop() then break end
        if not item or not item.Parent then continue end

        local rootPart = getRootPart()
        if not rootPart then break end

        local cf = getPivotCFrame(item)
        if cf then
            if isInsideCampfireRadius(cf.Position) then
                continue
            end

            rootPart.CFrame = cf + Vector3.new(0, 2.5, 0)
            task.wait(0.1)

            if type(firetouchinterest) == "function" then
                local part = item:IsA("BasePart") and item or item:FindFirstChildWhichIsA("BasePart", true)
                if part then
                    pcall(function()
                        firetouchinterest(rootPart, part, 0)
                        firetouchinterest(rootPart, part, 1)
                    end)
                end
            end

            spamEOnCurrentSpot(item, E_SPAM_COUNT, E_SPAM_DELAY, shouldStop)
            visited += 1
        end
    end

    return visited
end

-- ========================
-- UI estilo imagen (sin sus botones)
-- ========================
local THEME = {
    Bg = Color3.fromRGB(16, 15, 25),
    Panel = Color3.fromRGB(22, 20, 34),
    Card = Color3.fromRGB(48, 44, 68),
    CardHover = Color3.fromRGB(62, 57, 88),
    Border = Color3.fromRGB(10, 9, 16),
    Text = Color3.fromRGB(242, 242, 250),
    Muted = Color3.fromRGB(178, 174, 204),
    Accent = Color3.fromRGB(190, 160, 245),
    On = Color3.fromRGB(66, 175, 110),
    Danger = Color3.fromRGB(190, 68, 78),
}

local main = Instance.new("Frame")
main.Name = "MainWindow"
main.Size = UDim2.new(0, 440, 0, 290)
main.Position = UDim2.new(0.5, -220, 0.5, -145)
main.BackgroundColor3 = THEME.Bg
main.BorderSizePixel = 0
main.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 10)
mainCorner.Parent = main

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = THEME.Border
mainStroke.Thickness = 2
mainStroke.Parent = main

-- Pill flotante cuando está minimizada
local miniPill = Instance.new("TextButton")
miniPill.Name = "MiniPill"
miniPill.Size = UDim2.new(0, 112, 0, 34)
miniPill.Position = UDim2.new(0, 14, 0, 14)
miniPill.BackgroundColor3 = THEME.Bg
miniPill.Text = "Farm UI +"
miniPill.TextColor3 = THEME.Text
miniPill.TextSize = 14
miniPill.Font = Enum.Font.GothamBold
miniPill.Visible = false
miniPill.Parent = screenGui

local miniCorner = Instance.new("UICorner")
miniCorner.CornerRadius = UDim.new(0, 8)
miniCorner.Parent = miniPill

local miniStroke = Instance.new("UIStroke")
miniStroke.Color = THEME.Border
miniStroke.Thickness = 2
miniStroke.Parent = miniPill

-- Header
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 44)
header.BackgroundColor3 = THEME.Bg
header.BorderSizePixel = 0
header.Parent = main

local headerLine = Instance.new("Frame")
headerLine.Size = UDim2.new(1, 0, 0, 2)
headerLine.Position = UDim2.new(0, 0, 1, -2)
headerLine.BackgroundColor3 = THEME.Border
headerLine.BorderSizePixel = 0
headerLine.Parent = header

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -90, 1, 0)
titleLabel.Position = UDim2.new(0, 14, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "Farm UI"
titleLabel.TextColor3 = THEME.Text
titleLabel.TextSize = 22
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = header

local minBtn = Instance.new("TextButton")
minBtn.Name = "MinimizeButton"
minBtn.Size = UDim2.new(0, 34, 0, 28)
minBtn.Position = UDim2.new(1, -44, 0.5, -14)
minBtn.BackgroundColor3 = THEME.Card
minBtn.Text = "—"
minBtn.TextColor3 = THEME.Text
minBtn.TextSize = 16
minBtn.Font = Enum.Font.GothamBold
minBtn.Parent = header

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 6)
minCorner.Parent = minBtn

-- Sidebar izquierda
local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 122, 1, -44)
sidebar.Position = UDim2.new(0, 0, 0, 44)
sidebar.BackgroundColor3 = THEME.Panel
sidebar.BorderSizePixel = 0
sidebar.Parent = main

local sideLine = Instance.new("Frame")
sideLine.Size = UDim2.new(0, 2, 1, 0)
sideLine.Position = UDim2.new(1, -2, 0, 0)
sideLine.BackgroundColor3 = THEME.Border
sideLine.BorderSizePixel = 0
sideLine.Parent = sidebar

local homeTab = Instance.new("TextButton")
homeTab.Size = UDim2.new(1, -16, 0, 34)
homeTab.Position = UDim2.new(0, 8, 0, 10)
homeTab.BackgroundColor3 = THEME.Card
homeTab.Text = "Home"
homeTab.TextColor3 = THEME.Text
homeTab.TextSize = 15
homeTab.Font = Enum.Font.GothamMedium
homeTab.Parent = sidebar

local homeCorner = Instance.new("UICorner")
homeCorner.CornerRadius = UDim.new(0, 6)
homeCorner.Parent = homeTab

-- Contenedor scrolleable derecho
local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -134, 1, -54)
content.Position = UDim2.new(0, 128, 0, 50)
content.BackgroundTransparency = 1
content.ScrollBarThickness = 5
content.ScrollBarImageColor3 = THEME.Border
content.CanvasSize = UDim2.new(0, 0, 0, 0)
content.AutomaticCanvasSize = Enum.AutomaticSize.Y
content.Parent = main

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 8)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = content

local function setMinimized(state)
    isMinimized = state
    main.Visible = not state
    miniPill.Visible = state
end

minBtn.MouseButton1Click:Connect(function()
    setMinimized(true)
end)

miniPill.MouseButton1Click:Connect(function()
    setMinimized(false)
end)

-- Drag por header
do
    local dragging = false
    local dragStart, startPos
    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = main.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

local function makeCard(height, accentColor)
    local card = Instance.new("Frame")
    card.Size = UDim2.new(1, -10, 0, height or 42)
    card.BackgroundColor3 = THEME.Card
    card.BorderSizePixel = 0
    card.Parent = content

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 7)
    corner.Parent = card

    if accentColor then
        local stroke = Instance.new("UIStroke")
        stroke.Color = accentColor
        stroke.Thickness = 1
        stroke.Transparency = 0.55
        stroke.Parent = card
    end

    return card
end

local function createActionCard(labelText, badgeText, danger, callback)
    local card = makeCard(42, danger and THEME.Danger or nil)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.Parent = card

    local icon = Instance.new("TextLabel")
    icon.Size = UDim2.new(0, 26, 1, 0)
    icon.Position = UDim2.new(0, 10, 0, 0)
    icon.BackgroundTransparency = 1
    icon.Text = danger and "■" or "➤"
    icon.TextColor3 = danger and THEME.Danger or THEME.Accent
    icon.TextSize = 14
    icon.Font = Enum.Font.GothamBold
    icon.Parent = card

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -120, 1, 0)
    label.Position = UDim2.new(0, 38, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = THEME.Text
    label.TextSize = 15
    label.Font = Enum.Font.GothamMedium
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = card

    local badge = Instance.new("TextLabel")
    badge.Size = UDim2.new(0, 72, 0, 24)
    badge.Position = UDim2.new(1, -80, 0.5, -12)
    badge.BackgroundColor3 = THEME.Panel
    badge.Text = badgeText or "RUN"
    badge.TextColor3 = THEME.Muted
    badge.TextSize = 12
    badge.Font = Enum.Font.GothamBold
    badge.Parent = card

    local bCorner = Instance.new("UICorner")
    bCorner.CornerRadius = UDim.new(0, 5)
    bCorner.Parent = badge

    btn.MouseEnter:Connect(function() card.BackgroundColor3 = THEME.CardHover end)
    btn.MouseLeave:Connect(function() card.BackgroundColor3 = THEME.Card end)
    btn.MouseButton1Click:Connect(callback)
    return card, badge
end

local function createToggleCard(labelText, initialState, callback)
    local card = makeCard(42)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.Parent = card

    local circle = Instance.new("Frame")
    circle.Size = UDim2.new(0, 18, 0, 18)
    circle.Position = UDim2.new(0, 12, 0.5, -9)
    circle.BackgroundColor3 = initialState and THEME.On or THEME.Panel
    circle.Parent = card

    local cCorner = Instance.new("UICorner")
    cCorner.CornerRadius = UDim.new(1, 0)
    cCorner.Parent = circle

    local cStroke = Instance.new("UIStroke")
    cStroke.Color = initialState and THEME.On or THEME.Accent
    cStroke.Thickness = 2
    cStroke.Parent = circle

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -110, 1, 0)
    label.Position = UDim2.new(0, 40, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = THEME.Text
    label.TextSize = 15
    label.Font = Enum.Font.GothamMedium
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = card

    local stateBadge = Instance.new("TextLabel")
    stateBadge.Size = UDim2.new(0, 54, 0, 24)
    stateBadge.Position = UDim2.new(1, -64, 0.5, -12)
    stateBadge.BackgroundColor3 = initialState and THEME.On or THEME.Panel
    stateBadge.Text = initialState and "ON" or "OFF"
    stateBadge.TextColor3 = THEME.Text
    stateBadge.TextSize = 12
    stateBadge.Font = Enum.Font.GothamBold
    stateBadge.Parent = card

    local sCorner = Instance.new("UICorner")
    sCorner.CornerRadius = UDim.new(0, 5)
    sCorner.Parent = stateBadge

    local function setState(enabled)
        circle.BackgroundColor3 = enabled and THEME.On or THEME.Panel
        cStroke.Color = enabled and THEME.On or THEME.Accent
        stateBadge.BackgroundColor3 = enabled and THEME.On or THEME.Panel
        stateBadge.Text = enabled and "ON" or "OFF"
    end

    btn.MouseEnter:Connect(function() card.BackgroundColor3 = THEME.CardHover end)
    btn.MouseLeave:Connect(function() card.BackgroundColor3 = THEME.Card end)
    btn.MouseButton1Click:Connect(function()
        callback(setState)
    end)

    return setState
end

local function createInputCard(labelText, defaultVal, callback)
    local card = makeCard(42)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -100, 1, 0)
    label.Position = UDim2.new(0, 14, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = THEME.Text
    label.TextSize = 15
    label.Font = Enum.Font.GothamMedium
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = card

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(0, 66, 0, 26)
    box.Position = UDim2.new(1, -76, 0.5, -13)
    box.BackgroundColor3 = THEME.Panel
    box.Text = tostring(defaultVal)
    box.TextColor3 = THEME.Text
    box.TextSize = 13
    box.Font = Enum.Font.GothamBold
    box.ClearTextOnFocus = false
    box.Parent = card

    local bCorner = Instance.new("UICorner")
    bCorner.CornerRadius = UDim.new(0, 5)
    bCorne
