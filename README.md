-- Modern Fling GUI (StreamingEnabled Safe Edition)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- Create ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "NahFlingGui"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

-- Main Frame
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 260, 0, 180)
MainFrame.Position = UDim2.new(0.5, -130, 0.4, -90)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true -- Mobile touch friendly dragging
MainFrame.Parent = ScreenGui

local MainUICorner = Instance.new("UICorner")
MainUICorner.CornerRadius = UDim.new(0, 12)
MainUICorner.Parent = MainFrame

-- Title
local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Text = "NAH HUB | FLING"
Title.TextColor3 = Color3.fromRGB(0, 180, 255)
Title.TextSize = 18
Title.Font = Enum.Font.GothamBold
Title.Parent = MainFrame

-- Textbox for Target Name
local TextBox = Instance.new("TextBox")
TextBox.Name = "TargetInput"
TextBox.Size = UDim2.new(0, 220, 0, 35)
TextBox.Position = UDim2.new(0.5, -110, 0, 55)
TextBox.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
TextBox.BorderSizePixel = 0
TextBox.PlaceholderText = "Enter Player Name..."
TextBox.Text = ""
TextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
TextBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 130)
TextBox.TextSize = 14
TextBox.Font = Enum.Font.Gotham
TextBox.Parent = MainFrame

local BoxCorner = Instance.new("UICorner")
BoxCorner.CornerRadius = UDim.new(0, 8)
BoxCorner.Parent = TextBox

-- Toggle Button
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Name = "ToggleBtn"
ToggleBtn.Size = UDim2.new(0, 220, 0, 45)
ToggleBtn.Position = UDim2.new(0.5, -110, 0, 110)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 255)
ToggleBtn.BorderSizePixel = 0
ToggleBtn.Text = "START FLING"
ToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleBtn.TextSize = 16
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.Parent = MainFrame

local BtnCorner = Instance.new("UICorner")
BtnCorner.CornerRadius = UDim.new(0, 8)
BtnCorner.Parent = ToggleBtn

--- FLING LOGIC ---
local flingConnection
local isFlinging = false

local function getPlayerByPartialName(name)
    name = name:lower()
    for _, p in pairs(Players:GetPlayers()) do
        if p.Name:lower():sub(1, #name) == name or p.DisplayName:lower():sub(1, #name) == name then
            return p
        end
    end
    return nil
end

local function stopFlinging()
    isFlinging = false
    ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 255)
    ToggleBtn.Text = "START FLING"
    
    if flingConnection then flingConnection:Disconnect() end
    
    local Character = LocalPlayer.Character
    if Character then
        local HRP = Character:FindFirstChild("HumanoidRootPart")
        local Humanoid = Character:FindFirstChildOfClass("Humanoid")
        
        if HRP then
            if HRP:FindFirstChild("FlingSpin") then HRP.FlingSpin:Destroy() end
            if HRP:FindFirstChild("FlingAttachment") then HRP.FlingAttachment:Destroy() end
            HRP.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
        end
        if Humanoid then
            Humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
    end
end

local function startFlinging()
    local targetText = TextBox.Text
    if targetText == "" then return end
    
    local Target = getPlayerByPartialName(targetText)
    if not Target or Target == LocalPlayer then 
        TextBox.Text = ""
        TextBox.PlaceholderText = "Invalid Player!"
        task.wait(1.5)
        TextBox.PlaceholderText = "Enter Player Name..."
        return 
    end
    
    isFlinging = true
    ToggleBtn.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    ToggleBtn.Text = "STOP FLING"
    
    flingConnection = RunService.Heartbeat:Connect(function()
        local Character = LocalPlayer.Character
        local HRP = Character and Character:FindFirstChild("HumanoidRootPart")
        local Humanoid = Character and Character:FindFirstChildOfClass("Humanoid")
        
        local TargetChar = Target.Character
        local TargetHRP = TargetChar and TargetChar:FindFirstChild("HumanoidRootPart")
        
        if not isFlinging then stopFlinging() return end
        
        if HRP and TargetHRP and TargetHRP.Parent and Humanoid then
            Humanoid:ChangeState(Enum.HumanoidStateType.Physics)
            
            -- FIX 1: Explicitly tell your tablet client to download the map data where the target is
            pcall(function()
                LocalPlayer:RequestStreamAroundAsync(TargetHRP.Position)
            end)
            
            -- Setup invisible spin if missing
            if not HRP:FindFirstChild("FlingSpin") then
                local Attachment = Instance.new("Attachment")
                Attachment.Name = "FlingAttachment"
                Attachment.Parent = HRP
                
                local Spin = Instance.new("AngularVelocity")
                Spin.Name = "FlingSpin"
                Spin.MaxTorque = math.huge
                Spin.AngularVelocity = Vector3.new(0, 999999, 0)
                Spin.Attachment0 = Attachment
                Spin.Parent = HRP
            end
            
            -- Disable collisions so you don't get trapped in loading voxels
            for _, part in pairs(Character:GetChildren()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
            
            -- Lock position directly to target
            HRP.CFrame = TargetHRP.CFrame
            
            -- FIX 2: Optimized stable physics velocity to avoid breaking streaming engines
            HRP.AssemblyLinearVelocity = Vector3.new(3500, 3500, 3500)
        else
            stopFlinging()
        end
    end)
end

-- Button Trigger
ToggleBtn.MouseButton1Click:Connect(function()
    if isFlinging then
        stopFlinging()
    else
        startFlinging()
    end
end)
