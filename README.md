# Djdj.lua
-- SUWANA HUB — โครงสร้างหลักสำหรับ Roblox Studio (LocalScript)
-- หมายเหตุ: ส่วนที่ต้องผูกกับกลไกเฉพาะของเกมถูกทำเครื่องหมาย [TODO: เชื่อมต่อกับระบบเกมจริง]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

-- ==========================================
-- 1. โหลด Fluent UI และ Addons
-- ==========================================
local Fluent = loadstring(game:HttpGet(
    "https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"
))()

local SaveManager = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/dawid-scripts/Fluent/master/Addons/SaveManager.lua"
))()

local InterfaceManager = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/dawid-scripts/Fluent/master/Addons/InterfaceManager.lua"
))()

local Window = Fluent:CreateWindow({
    Title = "SUWANA HUB",
    SubTitle = "Auto Mine | Auto Sell",
    TabWidth = 160,
    Size = UDim2.fromOffset(580, 460),
    Acrylic = true,
    Theme = "Dark",
    MinimizeKey = Enum.KeyCode.LeftControl
})

local Tabs = {
    Main = Window:AddTab({
        Title = "Main",
        Icon = "home"
    }),
    Player = Window:AddTab({
        Title = "Player",
        Icon = "user"
    }),
    Visual = Window:AddTab({
        Title = "Visual",
        Icon = "eye"
    }),
    Settings = Window:AddTab({
        Title = "Settings",
        Icon = "settings"
    })
}

local Options = Fluent.Options

-- ==========================================
-- 2. การตั้งค่าและสถานะระบบ
-- ==========================================
local Config = {
    MinePosition = Vector3.new(-5661.0, 225.1, -3555.3),
    SellPosition = Vector3.new(411.8, 20.9, 11287.8),
    MaxSlots = 25,
    MineInterval = 0.2,
    SellDelay = 1.0
}

local State = {
    AutoMine = false,
    AutoSell = false,
    IsSellingCycle = false,
    CurrentSlots = 0,
    DefaultWalkSpeed = 16,
    DefaultJumpPower = 50,
    DefaultFOV = 70
}

-- ==========================================
-- 3. ฟังก์ชันพื้นฐานและการเชื่อมต่อระบบเกม
-- ==========================================
local function getCharacter()
    local character = LocalPlayer.Character
    if not character then
        return nil, nil
    end
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local rootPart = character:FindFirstChild("HumanoidRootPart")
    return character, humanoid, rootPart
end

-- [TODO: เชื่อมต่อกับระบบ Inventory / กระเป๋าแร่ของเกมจริง]
local function getCurrentMineralSlots()
    -- ตัวอย่างการนับจำนวน Tool ในกระเป๋าหรือ Backpack (ปรับให้ตรงกับโครงสร้างข้อมูลจริงของเกม)
    local count = 0
    local backpack = LocalPlayer:FindFirstChild("Backpack")
    if backpack then
        count += #backpack:GetChildren()
    end
    if LocalPlayer.Character then
        for _, item in ipairs(LocalPlayer.Character:GetChildren()) do
            if item:IsA("Tool") then
                count += 1
            end
        end
    end
    return math.clamp(count, 0, Config.MaxSlots)
end

local function isBagFull()
    State.CurrentSlots = getCurrentMineralSlots()
    return State.CurrentSlots >= Config.MaxSlots
end

-- [TODO: เชื่อมต่อกับระบบเดินทางของเกมที่อนุญาต เช่น Pathfinding หรือ Teleport ตามกติกาของแมพ]
local function moveToPosition(targetPos)
    local _, humanoid, rootPart = getCharacter()
    if not humanoid or not rootPart then
        return false
    end

    -- ตัวอย่างการใช้ Humanoid:MoveTo (ปรับเปลี่ยนตามระบบเคลื่อนที่ที่เกมรองรับ)
    humanoid:MoveTo(targetPos)
    local reached = humanoid.MoveToFinished:Wait()
    return reached
end

-- [TODO: เชื่อมต่อกับคำสั่งขุด / RemoteEvent / Tool ของเกมจริง]
local function performMineAction()
    -- วางโค้ดเรียกใช้เครื่องมือขุดหรือ Remote ที่เกมกำหนดไว้ที่นี่
end

-- [TODO: เชื่อมต่อกับคำสั่งขายแร่ / RemoteEvent / Dialog ของ NPC ในเกมจริง]
local function performSellAction()
    -- วางโค้ดส่งคำสั่งขายแร่ที่ NPC ที่นี่
    task.wait(Config.SellDelay)
end

-- ==========================================
-- 4. ลำดับการทำงาน Auto Mine และ Auto Sell
-- ==========================================
local function runSellCycle()
    if State.IsSellingCycle then
        return
    end
    State.IsSellingCycle = true

    -- 1. หยุดขุดชั่วคราวเพื่อเข้าสู่ขั้นตอนขาย
    local wasAutoMineEnabled = State.AutoMine

    -- 2. เดินทางไป NPC ขาย
    moveToPosition(Config.SellPosition)

    -- 3. ขายแร่ทั้งหมด
    if State.AutoSell or wasAutoMineEnabled then
        performSellAction()
    end

    -- 4. กลับไปยังจุดขุด
    if wasAutoMineEnabled and State.AutoMine then
        moveToPosition(Config.MinePosition)
    end

    State.IsSellingCycle = false
end

task.spawn(function()
    while true do
        if State.AutoMine and not State.IsSellingCycle then
            if isBagFull() then
                if State.AutoSell then
                    runSellCycle()
                else
                    -- กระเป๋าเต็มและไม่ได้เปิด Auto Sell ให้หยุดขุดทันที
                    State.AutoMine = false
                    if Options.AutoMineToggle then
                        Options.AutoMineToggle:SetValue(false)
                    end
                end
            else
                performMineAction()
            end
        end
        task.wait(Config.MineInterval)
    end
end)

-- ==========================================
-- 5. ส่วนประกอบ UI ในแต่ละ Tab
-- ==========================================
-- Main Tab
local BagStatusParagraph = Tabs.Main:AddParagraph({
    Title = "สถานะกระเป๋าแร่",
    Content = "จำนวนช่องที่ใช้: 0 / " .. tostring(Config.MaxSlots)
})

local AutoMineToggle = Tabs.Main:AddToggle("AutoMineToggle", {
    Title = "Auto Mine",
    Description = "เปิด/ปิดการขุดอัตโนมัติ (หยุดทันทีเมื่อกระเป๋าเต็มหากไม่เปิด Auto Sell)",
    Default = false
})

AutoMineToggle:OnChanged(function(value)
    State.AutoMine = value
    if value and not State.IsSellingCycle then
        if isBagFull() and State.AutoSell then
            task.spawn(runSellCycle)
        end
    end
end)

local AutoSellToggle = Tabs.Main:AddToggle("AutoSellToggle", {
    Title = "Auto Sell",
    Description = "เดินทางไปขายแร่และกลับจุดขุดอัตโนมัติเมื่อครบ " .. tostring(Config.MaxSlots) .. " ช่อง",
    Default = false
})

AutoSellToggle:OnChanged(function(value)
    State.AutoSell = value
    if value and State.AutoMine and isBagFull() and not State.IsSellingCycle then
        task.spawn(runSellCycle)
    end
end)

Tabs.Main:AddButton({
    Title = "Go To Mine",
    Description = "เดินทางไปยังพิกัดจุดขุด",
    Callback = function()
        task.spawn(function()
            moveToPosition(Config.MinePosition)
        end)
    end
})

Tabs.Main:AddButton({
    Title = "Go To Sell NPC",
    Description = "เดินทางไปยังพิกัด NPC ขายแร่",
    Callback = function()
        task.spawn(function()
            moveToPosition(Config.SellPosition)
        end)
    end
})

-- อัปเดตข้อมูลกระเป๋าบน UI อย่างต่อเนื่อง
task.spawn(function()
    while true do
        local current = getCurrentMineralSlots()
        State.CurrentSlots = current
        BagStatusParagraph:SetDesc(
            string.format("จำนวนช่องที่ใช้: %d / %d (%s)",
                current,
                Config.MaxSlots,
                current >= Config.MaxSlots and "กระเป๋าเต็ม" or "พร้อมขุด")
        )
        task.wait(0.5)
    end
end)

-- Player Tab
local WalkSpeedSlider = Tabs.Player:AddSlider("WalkSpeedSlider", {
    Title = "WalkSpeed",
    Description = "ปรับความเร็วในการเดินของตัวละคร",
    Default = State.DefaultWalkSpeed,
    Min = 8,
    Max = 100,
    Rounding = 0,
    Callback = function(value)
        local _, humanoid = getCharacter()
        if humanoid then
            humanoid.WalkSpeed = value
        end
    end
})

local JumpPowerSlider = Tabs.Player:AddSlider("JumpPowerSlider", {
    Title = "JumpPower",
    Description = "ปรับแรงกระโดดของตัวละคร",
    Default = State.DefaultJumpPower,
    Min = 20,
    Max = 150,
    Rounding = 0,
    Callback = function(value)
        local _, humanoid = getCharacter()
        if humanoid then
            humanoid.UseJumpPower = true
            humanoid.JumpPower = value
        end
    end
})

LocalPlayer.CharacterAdded:Connect(function(character)
    local humanoid = character:WaitForChild("Humanoid", 5)
    if humanoid then
        if Options.WalkSpeedSlider then
            humanoid.WalkSpeed = Options.WalkSpeedSlider.Value
        end
        if Options.JumpPowerSlider then
            humanoid.UseJumpPower = true
            humanoid.JumpPower = Options.JumpPowerSlider.Value
        end
    end
end)

-- Visual Tab
local FovSlider = Tabs.Visual:AddSlider("CameraFovSlider", {
    Title = "Camera FOV",
    Description = "ปรับมุมมองกล้อง (Field of View)",
    Default = State.DefaultFOV,
    Min = 40,
    Max = 120,
    Rounding = 0,
    Callback = function(value)
        local camera = Workspace.CurrentCamera
        if camera then
            camera.FieldOfView = value
        end
    end
})

-- ==========================================
-- 6. SaveManager และ InterfaceManager
-- ==========================================
SaveManager:SetLibrary(Fluent)
InterfaceManager:SetLibrary(Fluent)

SaveManager:IgnoreThemeSettings()
SaveManager:SetIgnoreIndexes({})

InterfaceManager:SetFolder("SUWANA-HUB")
SaveManager:SetFolder("SUWANA-HUB/configs")

InterfaceManager:BuildInterfaceSection(Tabs.Settings)
SaveManager:BuildConfigSection(Tabs.Settings)

Window:SelectTab(1)
SaveManager:LoadAutoloadConfig()
