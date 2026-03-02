--[=[
 d888b  db    db d888888b      .d888b.      db      db    db  .d8b.  
88' Y8b 88    88   `88'        VP  `8D      88      88    88 d8' `8b 
88      88    88    88            odD'      88      88    88 88ooo88 
88  ooo 88    88    88          .88'        88      88    88 88~~~88 
88. ~8~ 88b  d88   .88.        j88.         88booo. 88b  d88 88   88    @uniquadev
 Y888P  ~Y8888P' Y888888P      888888D      Y88888P ~Y8888P' YP   YP  CONVERTER 
]=]

-- Instances: 14 | Scripts: 1 | Modules: 0 | Tags: 0
local G2L = {};

-- StarterGui.CoreService
G2L["1"] = Instance.new("ScreenGui", game.CoreGui);
G2L["1"]["IgnoreGuiInset"] = true;
G2L["1"]["ScreenInsets"] = Enum.ScreenInsets.DeviceSafeInsets;
G2L["1"]["Name"] = [[CoreService]];
G2L["1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;
G2L["1"]["ResetOnSpawn"] = false;


-- StarterGui.CoreService.BackgroundDevice
G2L["2"] = Instance.new("Frame", G2L["1"]);
G2L["2"]["BorderSizePixel"] = 0;
G2L["2"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["2"]["Size"] = UDim2.new(1, 0, 1, 0);
G2L["2"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["2"]["Name"] = [[BackgroundDevice]];
G2L["2"]["BackgroundTransparency"] = 1;


-- StarterGui.CoreService.BackgroundDevice.NoticeTable
G2L["3"] = Instance.new("Frame", G2L["2"]);
G2L["3"]["BorderSizePixel"] = 0;
G2L["3"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["3"]["Size"] = UDim2.new(0.25718, 0, 0.71764, 0);
G2L["3"]["Position"] = UDim2.new(0.74282, 0, 0.28236, 0);
G2L["3"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["3"]["Name"] = [[NoticeTable]];
G2L["3"]["BackgroundTransparency"] = 1;


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.UIListLayout
G2L["4"] = Instance.new("UIListLayout", G2L["3"]);
G2L["4"]["HorizontalAlignment"] = Enum.HorizontalAlignment.Right;
G2L["4"]["Padding"] = UDim.new(0, 16);
G2L["4"]["VerticalAlignment"] = Enum.VerticalAlignment.Bottom;
G2L["4"]["SortOrder"] = Enum.SortOrder.LayoutOrder;


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.UIPadding
G2L["5"] = Instance.new("UIPadding", G2L["3"]);
G2L["5"]["PaddingBottom"] = UDim.new(0, 5);


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame
G2L["6"] = Instance.new("Frame", G2L["3"]);
G2L["6"]["BorderSizePixel"] = 0;
G2L["6"]["BackgroundColor3"] = Color3.fromRGB(40, 40, 40);
G2L["6"]["Size"] = UDim2.new(0.89911, 0, 0.1522, 0);
G2L["6"]["Position"] = UDim2.new(0.12851, 0, 0.8676, 0);
G2L["6"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["6"]["Name"] = [[NoticeFrame]];


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.Icon
G2L["7"] = Instance.new("ImageLabel", G2L["6"]);
G2L["7"]["BorderSizePixel"] = 0;
G2L["7"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
-- [ERROR] cannot convert ImageContent, please report to "https://github.com/uniquadev/GuiToLuaConverter/issues"
G2L["7"]["AnchorPoint"] = Vector2.new(0.5, 0.5);
G2L["7"]["Image"] = [[rbxassetid://17616650704]];
G2L["7"]["Size"] = UDim2.new(0.20327, 0, 0.87249, 0);
G2L["7"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["7"]["BackgroundTransparency"] = 1;
G2L["7"]["Name"] = [[Icon]];
G2L["7"]["Position"] = UDim2.new(0.12, 0, 0.5, 0);


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.Icon.UIAspectRatioConstraint
G2L["8"] = Instance.new("UIAspectRatioConstraint", G2L["7"]);



-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.Title
G2L["9"] = Instance.new("TextLabel", G2L["6"]);
G2L["9"]["TextWrapped"] = true;
G2L["9"]["ZIndex"] = 2;
G2L["9"]["BorderSizePixel"] = 0;
G2L["9"]["TextSize"] = 9;
G2L["9"]["TextXAlignment"] = Enum.TextXAlignment.Left;
G2L["9"]["TextScaled"] = true;
G2L["9"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["9"]["FontFace"] = Font.new([[rbxasset://fonts/families/SourceSansPro.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["9"]["TextColor3"] = Color3.fromRGB(255, 255, 255);
G2L["9"]["BackgroundTransparency"] = 1;
G2L["9"]["AnchorPoint"] = Vector2.new(0.5, 0.5);
G2L["9"]["Size"] = UDim2.new(0.85189, 0, 0.2539, 0);
G2L["9"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["9"]["Text"] = [[hello welcom tanks for gooning]];
G2L["9"]["Name"] = [[Title]];
G2L["9"]["Position"] = UDim2.new(0.43256, 0, -0.14195, 0);


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.Title.UIPadding
G2L["a"] = Instance.new("UIPadding", G2L["9"]);
G2L["a"]["PaddingBottom"] = UDim.new(0, 1);


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.Content
G2L["b"] = Instance.new("TextLabel", G2L["6"]);
G2L["b"]["TextWrapped"] = true;
G2L["b"]["BorderSizePixel"] = 0;
G2L["b"]["TextSize"] = 14;
G2L["b"]["TextXAlignment"] = Enum.TextXAlignment.Left;
G2L["b"]["TextScaled"] = true;
G2L["b"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
G2L["b"]["FontFace"] = Font.new([[rbxasset://fonts/families/SourceSansPro.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["b"]["TextColor3"] = Color3.fromRGB(255, 255, 255);
G2L["b"]["BackgroundTransparency"] = 1;
G2L["b"]["AnchorPoint"] = Vector2.new(0.5, 0.5);
G2L["b"]["Size"] = UDim2.new(0.70789, 0, 0.63749, 0);
G2L["b"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["b"]["Text"] = [[so basiclly your a huge skid i know it]];
G2L["b"]["Name"] = [[Content]];
G2L["b"]["Position"] = UDim2.new(0.59, 0, 0.5, 0);


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.TopBar
G2L["c"] = Instance.new("Frame", G2L["6"]);
G2L["c"]["BorderSizePixel"] = 0;
G2L["c"]["BackgroundColor3"] = Color3.fromRGB(64, 64, 64);
G2L["c"]["Size"] = UDim2.new(1, 0, 0.29986, 0);
G2L["c"]["Position"] = UDim2.new(0, 0, -0.29739, 0);
G2L["c"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["c"]["Name"] = [[TopBar]];


-- StarterGui.CoreService.BackgroundDevice.NoticeTable.NoticeFrame.Audio
G2L["d"] = Instance.new("Sound", G2L["6"]);
G2L["d"]["RollOffMode"] = Enum.RollOffMode.InverseTapered;
G2L["d"]["Name"] = [[Audio]];
G2L["d"]["SoundId"] = [[rbxassetid://17525305988]];


-- StarterGui.CoreService.BackgroundDevice.LocalScript
G2L["e"] = Instance.new("LocalScript", G2L["2"]);



-- StarterGui.CoreService.BackgroundDevice.LocalScript
local function C_e()
local script = G2L["e"];
	local NoticeFrame = script.Parent.NoticeTable.NoticeFrame
	NoticeFrame.Visible = false
	
	local function Init()
		local function Notice(Title, Content, Icon, Audio, TimeOut)
			local CloneFrame = NoticeFrame:Clone()
			CloneFrame.Parent = NoticeFrame.Parent
			CloneFrame.Visible = true
			CloneFrame.Title = Title
			CloneFrame.Content = Content
			CloneFrame.Audio.SoundId = Audio
	
			if Audio and Audio ~= "" then
				CloneFrame.Audio.SoundId = Audio
				CloneFrame.Audio:Play()
			else
				return
			end
	
			wait(TimeOut)
			CloneFrame:Destroy()
		end
	
	end
	
	return Init
end;
task.spawn(C_e);

return G2L["1"], require;
