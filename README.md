# Botoes-e-frames-
local TweenService = game:GetService("TweenService")
local gui = script.Parent

local frame1 = gui:FindFirstChild("Frame1")
local frame2 = gui:FindFirstChild("Frame2")
if not frame1 or not frame2 then return end

local buttons = {
    frame1:FindFirstChild("CreditsButton"),
    frame1:FindFirstChild("ShopButton"),
    frame1:FindFirstChild("UpdatesButton"),
    frame1:FindFirstChild("PlayButton")
}

local buttonShownPositions = {}
for _, btn in buttons do
    if btn then
        buttonShownPositions[btn.Name] = btn.Position
    end
end

local function getHiddenRightPos(btn)
    return UDim2.new(0.1, 0, btn.Position.Y.Scale, btn.Position.Y.Offset)
end

-- Set initial position of buttons to hidden right when game starts
for _, btn in buttons do
    if btn then
        btn.Position = getHiddenRightPos(btn)
        btn.Visible = true
        btn.TextTransparency = 0
        btn.BackgroundTransparency = 0
    end
end

local function restoreButtons()
    for _, btn in buttons do
        if btn then
            btn.Position = getHiddenRightPos(btn)
            btn.Visible = true
            TweenService:Create(btn, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Position = buttonShownPositions[btn.Name], TextTransparency = 0, BackgroundTransparency = 0}):Play()
        end
    end
end

local labels = {
    frame2:FindFirstChild("CreditsLabel"),
    frame2:FindFirstChild("ShopLabel"),
    frame2:FindFirstChild("UpdatesLabel")
}

for _, label in labels do
    if label then
        local back = label:FindFirstChild("Back")
        if back and back:IsA("TextButton") then
            back.MouseButton1Click:Connect(function()
                restoreButtons()
            end)
        end
    end
end

