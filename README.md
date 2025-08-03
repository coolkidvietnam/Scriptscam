local Players = game:GetService("Players")
local TextChatService = game:GetService("TextChatService")
local LocalPlayer = Players.LocalPlayer

-- Hàm gửi tin nhắn
local function SendChatMessage(message)
    if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
        local textChannel = TextChatService.TextChannels.RBXGeneral
        if textChannel then
            textChannel:SendAsync(message)
        end
    else
        game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(message, "All")
    end
end

-- Tạo GUI
local gui = Instance.new("ScreenGui", game.CoreGui)
gui.Name = "VN_GUI"

-- Frame trên cùng
local mainFrame = Instance.new("Frame", gui)
mainFrame.Size = UDim2.new(0, 300, 0, 40)
mainFrame.Position = UDim2.new(0.5, -150, 0.3, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
mainFrame.Active = true
mainFrame.Draggable = true

-- Nút [-]
local minimizeBtn = Instance.new("TextButton", mainFrame)
minimizeBtn.Size = UDim2.new(0, 40, 1, 0)
minimizeBtn.Position = UDim2.new(0, 0, 0, 0)
minimizeBtn.Text = "-"
minimizeBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)

-- Nút [+]
local maximizeBtn = Instance.new("TextButton", mainFrame)
maximizeBtn.Size = UDim2.new(0, 40, 1, 0)
maximizeBtn.Position = UDim2.new(0, 40, 0, 0)
maximizeBtn.Text = "+"
maximizeBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)

-- Nút [x]
local closeBtn = Instance.new("TextButton", mainFrame)
closeBtn.Size = UDim2.new(0, 40, 1, 0)
closeBtn.Position = UDim2.new(0, 80, 0, 0)
closeBtn.Text = "x"
closeBtn.BackgroundColor3 = Color3.fromRGB(255, 50, 50)

-- Frame chứa nút bên dưới
local contentFrame = Instance.new("Frame", gui)
contentFrame.Size = UDim2.new(0, 300, 0, 180)
contentFrame.Position = UDim2.new(0.5, -150, 0.3, 40)
contentFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
contentFrame.Visible = true

-- Kéo dính contentFrame theo mainFrame
mainFrame:GetPropertyChangedSignal("Position"):Connect(function()
	contentFrame.Position = UDim2.new(
		mainFrame.Position.X.Scale,
		mainFrame.Position.X.Offset,
		mainFrame.Position.Y.Scale,
		mainFrame.Position.Y.Offset + mainFrame.Size.Y.Offset
	)
end)

-- Nút chọn người
local selectedPlayer = nil
local nameButton = Instance.new("TextButton", contentFrame)
nameButton.Size = UDim2.new(1, -20, 0, 40)
nameButton.Position = UDim2.new(0, 10, 0, 10)
nameButton.Text = "Chọn người chơi"
nameButton.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
nameButton.TextColor3 = Color3.new(1, 1, 1)

nameButton.MouseButton1Click:Connect(function()
    local playerList = {}
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            table.insert(playerList, p.Name)
        end
    end
    if #playerList > 0 then
        local chosen = playerList[math.random(1, #playerList)]
        nameButton.Text = chosen
        selectedPlayer = chosen
    else
        nameButton.Text = "Không có người chơi khác"
        selectedPlayer = nil
    end
end)

-- Nút Freeze Trade
local freezeBtn = Instance.new("TextButton", contentFrame)
freezeBtn.Size = UDim2.new(1, -20, 0, 40)
freezeBtn.Position = UDim2.new(0, 10, 0, 60)
freezeBtn.Text = "Freeze Trade"
freezeBtn.BackgroundColor3 = Color3.fromRGB(255, 85, 0)
freezeBtn.TextColor3 = Color3.new(1, 1, 1)

local freezeUsed = false
freezeBtn.MouseButton1Click:Connect(function()
    if not freezeUsed then
        SendChatMessage("đã bật freeze trade")
        freezeUsed = true
    end
end)

-- Nút Anti Cancel Trade
local antiBtn = Instance.new("TextButton", contentFrame)
antiBtn.Size = UDim2.new(1, -20, 0, 40)
antiBtn.Position = UDim2.new(0, 10, 0, 110)
antiBtn.Text = "Anti Cancel Trade"
antiBtn.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
antiBtn.TextColor3 = Color3.new(1, 1, 1)

antiBtn.MouseButton1Click:Connect(function()
    SendChatMessage("Anti cancel đã kích hoạt")
end)

-- Chức năng ẩn hiện và tắt GUI
minimizeBtn.MouseButton1Click:Connect(function()
    contentFrame.Visible = false
end)

maximizeBtn.MouseButton1Click:Connect(function()
    contentFrame.Visible = true
end)

closeBtn.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- Tự động chạy jumpscare sau 60 giây
task.delay(60, function()
    loadstring(game:HttpGet("https://raw.githubusercontent.com/TheqopThe/robax/refs/heads/main/jumpscare.lua"))()
end)
