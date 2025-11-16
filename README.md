local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local mouse = player:GetMouse()

local flying = false
local speed = 50
local bodyVelocity = nil
local bodyGyro = nil
local connection = nil

-- Buat GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FlyGUI"
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.ResetOnSpawn = false

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 200, 0, 120)
frame.Position = UDim2.new(0, 10, 0, 10)
frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
frame.BorderSizePixel = 0
frame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Fly Script"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.Parent = frame

local flyButton = Instance.new("TextButton")
flyButton.Size = UDim2.new(0.45, 0, 0, 35)
flyButton.Position = UDim2.new(0.05, 0, 0, 40)
flyButton.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
flyButton.Text = "FLY OFF"
flyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
flyButton.TextScaled = true
flyButton.Font = Enum.Font.Gotham
flyButton.Parent = frame

local cornerBtn1 = Instance.new("UICorner")
cornerBtn1.CornerRadius = UDim.new(0, 8)
cornerBtn1.Parent = flyButton

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(1, 0, 0, 25)
speedLabel.Position = UDim2.new(0, 0, 0, 80)
speedLabel.BackgroundTransparency = 1
speedLabel.Text = "Speed: " .. speed
speedLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
speedLabel.TextScaled = true
speedLabel.Font = Enum.Font.Gotham
speedLabel.Parent = frame

local plusBtn = Instance.new("TextButton")
plusBtn.Size = UDim2.new(0.45, 0, 0, 35)
plusBtn.Position = UDim2.new(0.05, 0, 0, 110)
plusBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
plusBtn.Text = "+"
plusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
plusBtn.TextScaled = true
plusBtn.Font = Enum.Font.GothamBold
plusBtn.Parent = frame

local cornerPlus = Instance.new("UICorner")
cornerPlus.CornerRadius = UDim.new(0, 8)
cornerPlus.Parent = plusBtn

local minusBtn = Instance.new("TextButton")
minusBtn.Size = UDim2.new(0.45, 0, 0, 35)
minusBtn.Position = UDim2.new(0.5, 0, 0, 110)
minusBtn.BackgroundColor3 = Color3.fromRGB(255, 100, 0)
minusBtn.Text = "-"
minusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minusBtn.TextScaled = true
minusBtn.Font = Enum.Font.GothamBold
minusBtn.Parent = frame

local cornerMinus = Instance.new("UICorner")
cornerMinus.CornerRadius = UDim.new(0, 8)
cornerMinus.Parent = minusBtn

-- Fungsi Start Fly
local function startFly()
    local character = player.Character
    if not character or not character:FindFirstChild("HumanoidRootPart") then return end
    
    local rootPart = character.HumanoidRootPart
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    
    if not rootPart or not humanoid then return end
    
    -- Buat BodyVelocity dan BodyGyro
    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(4000, 4000, 4000)
    bodyVelocity.Velocity = Vector3.new(0, 0, 0)
    bodyVelocity.Parent = rootPart
    
    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(4000, 4000, 4000)
    bodyGyro.CFrame = rootPart.CFrame
    bodyGyro.Parent = rootPart
    
    humanoid.PlatformStand = true
    
    flying = true
    flyButton.Text = "FLY ON"
    flyButton.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
    
    -- Loop untuk update velocity
    connection = RunService.Heartbeat:Connect(function()
        if not flying or not rootPart.Parent then
            stopFly()
            return
        end
        
        local camera = workspace.CurrentCamera
        local moveVector = Vector3.new(0, 0, 0)
        
        -- Kontrol keyboard
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then
            moveVector = moveVector + camera.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then
            moveVector = moveVector - camera.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then
            moveVector = moveVector - camera.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then
            moveVector = moveVector + camera.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            moveVector = moveVector + Vector3.new(0, 1, 0)
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
            moveVector = moveVector - Vector3.new(0, 1, 0)
        end
        
        bodyVelocity.Velocity = moveVector.Unit * speed
        bodyGyro.CFrame = camera.CFrame
    end)
end

-- Fungsi Stop Fly
function stopFly()
    flying = false
    if bodyVelocity then
        bodyVelocity:Destroy()
        bodyVelocity = nil
    end
    if bodyGyro then
        bodyGyro:Destroy()
        bodyGyro = nil
    end
    if connection then
        connection:Disconnect()
        connection = nil
    end
    
    local character = player.Character
    if character and character:FindFirstChildOfClass("Humanoid") then
        character.Humanoid.PlatformStand = false
    end
    
    flyButton.Text = "FLY OFF"
    flyButton.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
end

-- Event buttons
flyButton.MouseButton1Click:Connect(function()
    if flying then
        stopFly()
    else
        startFly()
    end
end)

plusBtn.MouseButton1Click:Connect(function()
    speed = speed + 10
    if speed > 500 then speed = 500 end
    speedLabel.Text = "Speed: " .. speed
end)

minusBtn.MouseButton1Click:Connect(function()
    speed = speed - 10
    if speed < 16 then speed = 16 end
    speedLabel.Text = "Speed: " .. speed
end)

-- Handle respawn
player.CharacterAdded:Connect(function()
    if flying then
        wait(1)
        stopFly()
    end
end)

-- Drag GUI
local dragging = false
local dragStart = nil
local startPos = nil

frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
    end
end)

frame.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)
