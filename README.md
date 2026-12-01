-- ============================================================
-- ZV-UI — Biblioteca completa de arquivo único + vitrine
-- ============================================================
se não for game:IsLoaded() então
 jogo. Carregado:Espera()
fim

Local Services = setmetatable({}, {
 __index = função(_, serviceName)
        return cloneref(game:GetService(serviceName))
 fim,
})

Jogadores locais = Serviços. Jogadores
local: UserInputService= Services.UserInputService
local RunService      = Services.RunService
local TweenService    = Services.TweenService
HttpService local = Services.HttpService

local LocalPlayer = Players.LocalPlayer
local Mouse       = LocalPlayer:GetMouse()

função local GetGui()
 ok, hui local = pcall(gethui)
 Se estiver ok e Hui, então devolvam Hui End
    return cloneref(game:FindService("CoreGui"))
fim

local New   = Instance.new
local Color = Color3.fromRGB

Biblioteca local = {
    DefaultKeybind = Enum.KeyCode.RightControl,
 Conexões = {},

    ShortKeybindNames = {
        MouseButton1 = "MB1",
        MouseButton2 = "MB2",
        MouseButton3 = "MB3",
        Insert       = "INS",
        LeftAlt      = "LALT",
        LeftControl  = "LC",
        LeftShift    = "LS",
        RightAlt     = "RALT",
        RightControl = "RC",
        RightShift   = "RS",
        CapsLock     = "CAPS",
 Retorno = "RET",
        Backspace    = "BSP",
        BackSlash    = "BS",
    },

    WhitelistedMouseButtons = {
        Enum.UserInputType.MouseButton1,
        Enum.UserInputType.MouseButton2,
        Enum.UserInputType.MouseButton3,
    },

    BlacklistedKeys = {
 Enum.KeyCode.Desconhecido,
        Enum.KeyCode.W,
        Enum.KeyCode.A,
        Enum.KeyCode.S,
        Enum.KeyCode.D,
        Enum.KeyCode.Up,
        Enum.KeyCode.Left,
        Enum.KeyCode.Down,
        Enum.KeyCode.Right,
        Enum.KeyCode.Slash,
        Enum.KeyCode.Tab,
        Enum.KeyCode.Backspace,
        Enum.KeyCode.Escape,
    },

    SectionMeta    = {},
    OpenDropdowns  = {},
    InstanceThemeMap = {},
    Flags          = {},
    TabList        = {},
    ElementList    = {},
}

tema local = {
 Acento = Cor (115, 36, 223),
 Contorno = Cor(29, 29, 29),
 OutlineDark = Cor(0, 0, 0),
 TabBackground = Cor(41, 41, 41),
 Fundo = Cor(12, 12, 12),
 TextLight = Cor(255, 255, 255),
    TextDark            = Color(144, 144, 144),
 TextRisky = Cor(200, 0, 0),
 Branco = Cor(255, 255, 255),
 DropdownOptionBg = Color(60, 60, 60),
 TabUnselected = Color(51, 51, 51),
 ComponentBackground = Cor(38, 38, 38),
 SectionBackground = Cor(20, 20, 20),
 TopBarBackground = Cor(27, 25, 33)
}

local Renderer = {}

function Renderer:TrackProperty(instância, propriedade, themeKey)
 se Library.InstanceThemeMap[instance] então
        Library.InstanceThemeMap[instance][property] = themeKey
    else
        Library.InstanceThemeMap[instance] = { [property] = themeKey }
 fim
fim

function Renderer:Create(className, properties, children)
 local ok, resultado = pcall(função()
        local inst = New(className)

 para prop, val em pares (proprietats) faça
 se prop:find("Color") e type(val) == "string" e className ~= "UIGradient" então
                Renderer:TrackProperty(inst, prop, val)
 inst[prop] = Tema[val]
            else
                inst[prop] = val
 fim
 fim

 se filhos então
 para _, filho em pares (filhos) faça
 criança. Pai = inst
 fim
 fim

 retorno instante
 fim)

 se estiver ok, então retorne o resultado final
    warn("[ZV-UI] Failed to create:", className, result)
 retorno zero
fim

function Renderer:SetTheme(key, newColor)
 if Theme[key] == newColor então return end
    Theme[key] = newColor

 para inst, props em pares (Library.InstanceThemeMap) fazem
 para prop, trackedKey em pares (props) faça
 if trackedKey == chave então
                inst[prop] = newColor
 fim
 fim
 fim
fim

function Renderer:Connect(signal, callback)
 conexão local
    local ok, err = pcall(function()
 conexão = sinal:Conectar(callback)
 fim)
 Se não estiver tudo bem, então
 warn("[ZV-UI] Falha na conexão do sinal:", err)
 retorno zero
 fim
 table.insert(Library.Connections, conexão)
 retorno de conexão
fim

function Renderer:Ripple(pai, x, y)
 se não for o pai, então retornar fim
 Pai. ClipsDescendants = verdadeiro

 ondulação local = Novo("ImageLabel")
 Ondulação. ScaleType = Enum.ScaleType.Stretch
 Ondulação. Pai = pai
 Ondulação. TransparênciaAntecedente = 1
 Ondulação. ZIndex = 10
 Ondulação. Imagem = "rbxassetid://266543268"
 Ondulação. ImageColor3 = Cor(210, 210, 210)
 Ondulação. ImageTransparency = 0,4

 canto local = Novo("UICorner")
 Canto. CornerRadius = UDim.new(0, 4)
 Canto. Pai = ondulação

 Ondulação. Posição = UDim2.new(0, x - ondulação. AbsolutePosition.X, 0, y - ondulação. AbsolutePosition.Y)

 Tamanho local = pai. AbsoluteSize
 diâmetro local = math.max(tamanho. X, tamanho. Y) * 1,5

    ripple:TweenSizeAndPosition(
 UDim2.new (0, diâmetro, 0, diâmetro),
 UDim2.new (0,5, -diâmetro / 2, 0,5, -diâmetro / 2),
 "Out", "Quad", 0,5, false, nil
    )
    TweenService:Create(ripple, TweenInfo.new(0.6, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut), {
        ImageTransparency = 1,
 }):P lay()

    task.wait(0.6)
 Ripple:Destroy()
fim

função Renderer:Fade(frame, visível)
    task.spawn(function()
 texto local Tween = TweenInfo.new(0.4, Enum.EasingStyle.Exponential)
        local frameTween = TweenInfo.new(0.7, Enum.EasingStyle.Exponential)

 para _, desc em pares(frame:GetDescendants()) faça
 se desc:IsA("TextLabel") ou desc:IsA("TextButton") ou desc:IsA("TextBox") então
 TweenService:Create(desc, textTween, { TextTransparency = visible e 0 ou 1 }):P lay()
 fim
 fim
 para _, desc em pares(frame:GetDescendants()) faça
 se desc:IsA("UIStroke") então
 TweenService:Create(desc, textTween, { Transparency = visible e 0 ou 1 }):P lay()
 fim
 fim
 para _, desc em pares(frame:GetDescendants()) faça
 if (desc:IsA("Frame") ou desc:IsA("ScrollingFrame")) e desc. BackgroundTransparency ~= 1 então
 local alfa = visível e 0 ou 0,9
 TweenService:Create(desc, frameTween, { BackgroundTransparency = alpha }):P lay()
 TweenService:Create(desc. Pai, frameTween, { BackgroundTransparency = alpha }):P lay()
 fim
 fim

 task.delay(0.5, function() frame. Visível = extremidade visível)
 fim)
fim

function Renderer:MouseOverOpenElement()
 para quadro em pares (Library.OpenDropdowns), faça
 local POS = moldura. AbsolutePosition
 Tamanho local = moldura. AbsoluteSize
 se Mouse.X >= pos. X e Mouse.X <= pos. X + tamanho. X
 e Mouse.Y >= pos. Y e Mouse.Y <= pos. Tamanho Y +. Então Y
 retorno verdadeiro
 fim
 fim
    return false
fim

function Renderer:AddTooltip(text, hoverTarget, container)
 dica local = Renderizador:Create("Frame", {
        BackgroundColor3 = "Background",
        BorderColor3     = "Outline",
        ZIndex           = 1,
 Visível = falso,
        AnchorPoint      = Vector2.new(0, 0),
        AutomaticSize    = Enum.AutomaticSize.XY,
 Tamanho = UDim2.new(0, 60, 0, 16),
 Pai = contêiner,
    })

 label local = Renderer:Create("TextLabel", {
        FontFace          = Font.fromEnum(Enum.Font.Code),
        ZIndex            = 1,
        TextColor3        = "TextLight",
        TextSize          = 14,
        TextWrapped       = true,
        TextXAlignment    = Enum.TextXAlignment.Center,
 TextoYAlignment = Enum.TextYAlignment.Center,
        AutomaticSize     = Enum.AutomaticSize.X,
 TransparênciaBackgroundT= 1,
        BorderSizePixel   = 0,
 Tamanho = UDim2.new(1, 0, 1, 0),
 Pai = dica de ferramenta,
    })

    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingTop = UDim.new(0,4), Parent = tooltip })

    UserInputService.InputChanged:Connect(function(input)
 se uma dica de ferramenta. Visível e entrada. UserInputType == Enum.UserInputType.MouseMovement então
 mouse local = UserInputService:GetMouseLocation()
 Dica de ferramenta. Posição = UDim2.fromOffset(
 Mouse. X - contêiner. AbsolutePosition.X,
 Mouse. Y - 2
            )
 fim
 fim)

 Renderizador:Connect(hoverTarget.MouseEnter, function()
 Dica de ferramenta. Visível = verdadeiro
 etiqueta. Texto = texto
 fim)
 Renderizador:Connect(hoverTarget.MouseLeave, function()
 Dica de ferramenta. Visível = falso
 fim)
fim

função Renderer.Proxify(destino)
 Ouvintes locais = {}
 local alterado = New("BindableEvent")
 alvo. Mudou = mudou. Evento

 alvo. GetPropertyChangedSignal = function(_, prop)
 evento local = Novo("BindableEvent")
 ouvintes[prop] = ouvintes[prop] ou {}
 table.insert(listeners[prop], evento)
 evento de retorno. Evento
 fim

 proxy local = { Interno = destino }
    setmetatable(proxy, {
 __index = função(_, chave) retorno alvo[chave] fim,
 __newindex = função(_, chave, val)
 local antigo = alvo[chave]
 alvo[chave] = val
 alterado:Fogo (chave, val, antigo)
 se os ouvintes[key] então
 para _, evt em ipairs(listeners[key]) faça
 evt:Fire (Val, antigo)
 fim
 fim
 fim,
    })
    return proxy
fim

function Renderer.Coerce(value, fallback, expectedType, shouldProxy)
 resultado local = typeof(value) == expectedType e valor ou fallback
 retorne shouldProxy e Renderer.Proxify(result) ou result
fim

função local EnsureFolder(path)
 se não for isfolder(path), então makefolder(path) end
 se não for isfolder(caminho.." \\Configs") depois makefolder(path.." \\Configs") fim
fim

função local ListConfigs(folderPath)
    EnsureFolder(folderPath)
 nomes locais = {}
 para _, arquivo em pares(listfiles(folderPath.." \\Configs"))
 names[#names+1] = file:gsub(folderPath.." \\Configs\\",""):gsub(".cfg","")
 fim
 Retorne nomes
fim

função local FindElementByFlag(flag)
 para _, el em pares (Library.ElementList) faça
 Se El. Flag == flag e depois retorne o final
 fim
fim

função local ColorToHSVString(c3)
    local h, s, v = c3:ToHSV()
    return ("rgb(%s,%s,%s)"):format(h, s, v)
fim

função local HSVStringToColor(str)
 partes locais = {}
 para n em (str:sub(5, #str-1)..","):gmatch("(.-),") faça
 partes[#parts+1] = tonumber(n)
 fim
 se #parts == 3 então retorne Color3.fromHSV(parts[1], parts[2], parts[3]) end
fim

local TabMeta     = {}
local SectionMeta = {}

Library.__index = Biblioteca
TabMeta.__index     = TabMeta
SectionMeta.__index = SectionMeta

MainFrame local
Tab Bar local
PageFrame local
local IsFirstTab = true

function Library:CreateWindow(config)
 config = config ou {}

 cfg local = {
 Title = Renderer.Coerce(config. Título, "Janela", "string", falso),
 GameTitle = Renderer.Coerce(config. GameTitle, "no game", "string", false),
 TabStyle = Renderer.Coerce(config. TabStyle, "Left", "string", false),
 Tabs = Renderer.Coerce(config. Tabulações, {}, "tabela", falso),
 Aberto = Renderer.Coerce(config. Aberto, falso, "booleano", falso),
    }

    local WatermarkGui = Renderer:Create("ScreenGui", { ResetOnSpawn = false, Parent = GetGui() })
 WatermarkGui.ZIndexBehavior = Enum.ZIndexComportamento.Irmão

 local WindowGui = Renderizador:Create("ScreenGui", { ResetOnSpawn = false, Parent = GetGui() })
    local NotifGui  = Renderer:Create("ScreenGui", { ResetOnSpawn = false, Parent = GetGui() })

 Renderizador:Create("UIListLayout", {
        SortOrder            = Enum.SortOrder.LayoutOrder,
        Padding              = UDim.new(0, 10),
        HorizontalAlignment  = Enum.HorizontalAlignment.Left,
 Pai = NotifGui,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,10), PaddingTop = UDim.new(0,40), Parent = NotifGui })

 local Frame = Renderizador:Create("Frame", {
        AnchorPoint     = Vector2.new(0.5, 0.5),
        BackgroundColor3 = "Background",
        BorderColor3    = "OutlineDark",
        BorderSizePixel = 2,
 Posição = UDim2.new(0.5, 0, 0.5, 0),
 Tamanho = UDim2.new(0, 700, 0, 640),
 Pai = WindowGui,
    })
    MainFrame = Frame

 local ResizeHandle = Renderizador:Create("ImageButton", {
        AnchorPoint          = Vector2.new(1, 1),
 TransparênciaBackgroundT= 1,
        BorderSizePixel      = 0,
 Posição = UDim2.new(1, 0, 1, 0),
 Tamanho = UDim2.new(0, 10, 0, 10),
 Pai = MainFrame,
    })

 Renderizador:Create("Frame", {
        BackgroundColor3 = "Outline",
        BorderMode       = Enum.BorderMode.Inset,
        BorderSizePixel  = 0,
 Posição = UDim2.new(0, 0, 0, 22),
 Tamanho = UDim2.new(1, 0, 0, 2),
 Pai = MainFrame,
    })

 Renderizador:Create("UIStroke", { cor = "outline", Parent = MainFrame })

 localDragHandleHandle = Renderer:Create("TextButton", {
        FontFace         = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
        TextSize         = 14,
 Texto = "",
 TransparênciaBackgroundT= 1,
        BorderSizePixel  = 0,
 Tamanho = UDim2.new(1, -80, 0, 20),
 Pai = MainFrame,
    })

 PreviewButton local = Renderer:Create("TextButton", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
        RichText         = true,
 Texto = "Prévia",
        TextColor3       = "TextDark",
        TextSize         = 13,
 AnchorPoint = vector2.new(1, 0),
        TextXAlignment   = Enum.TextXAlignment.Right,
 TransparênciaBackgroundT= 1,
 Tamanho = UDim2.new(0, 50, 0, 20),
 Posição = UDim2.new(1, -8, 0, 0),
 Pai = MainFrame,
    })

 local TitleLabel = Renderizador:Create("TextLabel", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
        RichText         = true,
 Texto = cfg. Título,
        TextColor3       = "TextLight",
        TextSize         = 13,
        TextXAlignment   = Enum.TextXAlignment.Left,
 TransparênciaBackgroundT= 1,
 Posição = UDim2.new(0, 8, 0, 0),
 Pai = MainFrame,
    })

 local SeparatorLabel = Renderizador:Create("TextLabel", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
        RichText         = true,
 Texto = "|",
        TextColor3       = "TextLight",
        TextSize         = 13,
        TextXAlignment   = Enum.TextXAlignment.Center,
 TransparênciaBackgroundT= 1,
 Posição = UDim2.new(1, 20, 0, 0),
 Pai = RótuloTítulo,
    })

    local GameTitleLabel = Renderer:Create("TextLabel", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
        RichText         = true,
 Texto = cfg. GameTitle,
        TextColor3       = "Accent",
        TextSize         = 13,
        TextXAlignment   = Enum.TextXAlignment.Left,
 TransparênciaBackgroundT= 1,
 Posição = UDim2.new(1, 4, 0, 0),
 Pai = SeparadorRótulo,
    })

 local TabBarFrame = Renderizador:Create("Frame", {
 TransparênciaBackgroundT= 1,
        BorderSizePixel        = 0,
 Posição = UDim2.new(0, 0, 0, 25),
 Tamanho = UDim2.new(1, 0, 0, 20),
 Pai = MainFrame,
    })
    TabBar = TabBarFrame

 alinhamento local = cfg. TabStyle == "Center" e Enum.HorizontalAlignment.Center
 ou cfg. TabStyle == "Right" e Enum.HorizontalAlignment.Right
 ou Enum.HorizontalAlignment.Left

 Renderizador:Create("UIListLayout", {
        FillDirection       = Enum.FillDirection.Horizontal,
        SortOrder           = Enum.SortOrder.LayoutOrder,
 HorizontalAlignment = alinhamento,
        VerticalAlignment   = Enum.VerticalAlignment.Center,
 Pai = TabBarFrame,
    })
 Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,8), Pai = TabBarFrame })

 local PageArea = Renderizador:Create("Frame", {
 TransparênciaBackgroundT= 1,
        BackgroundColor3       = "Background",
        BorderMode             = Enum.BorderMode.Inset,
        BorderSizePixel        = 0,
 Posição = UDim2.new(0, 8, 0, 54),
 Tamanho = UDim2.new(1, -16, 1.02, -76),
 Pai = MainFrame,
    })
    PageFrame = PageArea

    TitleLabel.Size     = UDim2.new(0, TitleLabel.TextBounds.X,     0, 20)
    SeparatorLabel.Size = UDim2.new(0, SeparatorLabel.TextBounds.X, 0, 20)
    GameTitleLabel.Size = UDim2.new(0, GameTitleLabel.TextBounds.X, 0, 20)

 função local MakeDraggable(handle, target, onMove)
        local startMouse, startPos
 Alça. InputBegan:Connect(função(entrada)
 se for input. UserInputType == Enum.UserInputType.MouseButton1 então
                startMouse = UserInputService:GetMouseLocation()
 startPos = alvo. AbsolutePosition
 fim
 fim)
        UserInputService.InputChanged:Connect(function(input)
 se for startPos e input. UserInputType == Enum.UserInputType.MouseMovement então
 local agora = UserInputService:GetMouseLocation()
 local delta = agora - startMouse
 startMouse = agora
 onMove(alvo. Posição + UDim2.fromOffset(delta. X, delta. Y))
 fim
 fim)
 Alça. InputEnded:Connect(function(input)
 se for input. UserInputType == Enum.UserInputType.MouseButton1 então
 startMouse, startPos = nulo, zero
 fim
 fim)
 fim

 função local MakeResizable(handle, target, minSize, onResize)
        local startMouse, startSize
 Alça. InputBegan:Connect(função(entrada)
 se for input. UserInputType == Enum.UserInputType.MouseButton1 então
                startMouse = UserInputService:GetMouseLocation()
 startSize = alvo. AbsoluteSize
 fim
 fim)
        UserInputService.InputChanged:Connect(function(input)
 se startSize e input. UserInputType == Enum.UserInputType.MouseMovement então
                local delta   = UserInputService:GetMouseLocation() - startMouse
                local newSize = startSize + delta
                onResize(UDim2.fromOffset(
                    math.max(minSize.X, newSize.X),
                    math.max(minSize.Y, newSize.Y)
                ))
 fim
 fim)
 Alça. InputEnded:Connect(function(input)
 se for input. UserInputType == Enum.UserInputType.MouseButton1 então
 startMouse, startSize = nulo, zero
 fim
 fim)
 fim

 MakeDraggable(DragHandle, MainFrame, function(pos) MainFrame.Position = final pos)
 MakeResizable(ResizeHandle, MainFrame, Vector2.new(400, 460), function(size) MainFrame.Size = tamanho final)

 função cfg:Watermark(_, nome de usuário, uid)
 label local = Renderer:Create("TextLabel", {
            FontFace         = Font.fromEnum(Enum.Font.Code),
            RichText         = true,
 Texto = "",
            TextColor3       = "TextLight",
            TextSize         = 13,
 Tamanho = UDim2.new(0, 60, 0, 25),
            BackgroundColor3 = "Background",
            AutomaticSize    = Enum.AutomaticSize.XY,
            TextXAlignment   = Enum.TextXAlignment.Left,
 Posição = UDim2.new(0.025, 0, 0.01, 0),
 Pai = WatermarkGui,
        })

 traço local = New("UIStroke", label)
 AVC. ApplyStrokeMode = "Borda"
 AVC. Color = Color3.new(1, 1, 1)
 gradiente local = New("UIGradient", traço)

        task.spawn(function()
 enquanto task.wait() faz
 hex local = Theme.Accent:ToHex()
 etiqueta. Texto = (" %s<font color='#%s'>.vip</font> | uid: <cor da fonte='#%s'>%s</font> | jogo: <cor da fonte='#%s'>%s</fonte>")
 :format(nome de usuário, hex, hex, uid ou "dev", hex, cfg. GameTitle)
 gradiente. Color = ColorSequence.new({
                    ColorSequenceKeypoint.new(0, Theme.Accent),
                    ColorSequenceKeypoint.new(1, Theme.OutlineDark),
                })
 gradiente. Rotação = (gradiente. Rotação + 0,8) % 360
 fim
 fim)
 fim

 função cfg:SetWatermark(habilitado)
 WatermarkGui.Enabled = habilitado
 fim

 função cfg:Notify(options)
 options = options ou {}
 Local Text = Opções. Text ou options.text ou "Notificação"
 Duração local = opções. Duração ou opções.duração ou 4
 Acento local = opções. Cor ou Tema. Destaque

 localStartTime = tick()

 local notifFrame = Renderizador:Create("Frame", {
            AutomaticSize    = Enum.AutomaticSize.Y,
            BackgroundColor3 = "Background",
            BorderColor3     = "Outline",
 Tamanho = UDim2.new(0, 160, 0, 27),
 Pai = NotifGui,
        })

 local progressBar = Renderizador:Create("Frame", {
            BorderSizePixel  = 0,
 Tamanho = UDim2.new(0, 0, 0, 2),
 Pai = notifFrame,
        })
 progressBar.BackgroundColor3 = acento

        Renderer:Create("TextLabel", {
            FontFace         = Font.fromEnum(Enum.Font.Code),
 Texto = texto,
            TextColor3       = "TextLight",
            TextDirection    = Enum.TextDirection.RightToLeft,
            TextSize         = 14,
            TextWrapped      = true,
            TextXAlignment   = Enum.TextXAlignment.Left,
 TextoYAlignment = Enum.TextYAlignment.Top,
            AutomaticSize    = Enum.AutomaticSize.Y,
 TransparênciaBackgroundT= 1,
            BorderSizePixel  = 0,
 Tamanho = UDim2.new(1, 0, 0.778, 0),
 Pai = notifFrame,
        })
        Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingTop = UDim.new(0,4), Parent = notifFrame })
        Renderer:Create("UIPadding", { PaddingBottom = UDim.new(0,4), Parent = notifFrame })

 local done = falso
 local conn = Renderizador:Connect(RunService.Heartbeat, function()
            local elapsed = tick() - startTime
 progressBar.Size = UDim2.new(elapsed / duração, 0, 0, 4)
 Se decorrido >= duração e não feito então
 feito = verdadeiro
                notifFrame:Destroy()
 fim
 fim)
 fim

 função cfg:Unload()
 para _, c em ipairs(Library.Connections) faça c:Disconnect() end
        WatermarkGui:Destroy()
        NotifGui:Destroy()
        WindowGui:Destroy()
 fim

    function cfg:SaveConfig(folderPath, configName)
        EnsureFolder(folderPath)
 dados locais = {}
 para _, el em pares (Library.ElementList) faça
 Se El. Marque então data[el. Flag] = Library.Flags[el. Fim da bandeira
 fim
 writefile(folderPath.." \\Configs\\".. configName..". cfg", HttpService:JSONEncode(data))
 fim

    function cfg:LoadConfig(folderPath, configName)
 se não for table.find(ListConfigs(folderPath), configName), então return end
 local data = HttpService:JSONDecode(readfile(folderPath.." \\Configs\\".. configName..". cfg"))
 para flag, val in pairs(data) do
            local el = FindElementByFlag(flag)
 se el então
 Se El. IsMultiDropdown então
 para _, v em pares(val) faça
 El. Padrão[#el. Padrão+1] = v
 El. Valor = v
 fim
 elseif el. IsColorPicker e type(val) == "string" e val:sub(1,3) == "rgb" então
                    local c = HSVStringToColor(val)
 Se c, então el. Padrão = c end
                else
 El. Padrão = val
 fim
 fim
 fim
 fim

 função cfg:DeleteConfig(folderPath, configName)
 se o ficheiro .find(ListConfigs(folderPath), configName) então
 delfile(folderPath.." \\Configs\\".. configName..". cfg")
 fim
 fim

    function cfg:GetConfigList(folderPath)
        return ListConfigs(folderPath)
 fim

    function cfg:AddSettingsTab(folderPath)
        local settingsTab  = cfg:AddTab({ Title = " Settings " })
        local uiSection    = settingsTab:AddGroupBox({ Title = "UI",      Side = "Left"   })
        local creditSection= settingsTab:AddGroupBox({ Title = "Credits", Side = "Middle" })

 creditSection:AddLabel({ texto = "Overlord: luabyte" })
        creditSection:AddLabel({ Text = "CEO: lek"          })
        creditSection:AddLabel({ Text = "UI Dev: qw"        })
        creditSection:AddLine()
        creditSection:AddLabel({ Text = "Staff: till"       })
        creditSection:AddLabel({ Text = "Staff: oldticket"  })
        creditSection:AddLine()
 creditSection:AddLabel({ texto = "Richest: cedy" })
 creditSection:AddLabel({ texto = "Hecker: hamster" })

        uiSection:AddButton({
 Título = "Descarregar",
            Callback = function() task.wait(1) cfg:Unload() end,
        })

        uiSection:AddKeyPicker({
 Título = "UI Keybind",
 Bandeira = "UI_Keybind",
 Padrão = "RightControl",
 Modo = "Toggle",
 Valor = true,
 Callback = função(estado) Renderizador:Fim de Esvaziamento (MainFrame, estado),
        })

 Renderizador:Fade (MainFrame, true)

        uiSection:AddColorPicker({
 Título = "Cor de Destaque",
 Bandeira = "UI_Accent",
 Padrão = Theme.Accent,
 Callback = function(color) Renderizador:SetTheme("Accent", color) fim,
        })

        uiSection:AddToggle({
 Título = "Watermark",
 Bandeira = "UI_Watermark",
 Padrão = false,
 Callback = função(estado) cfg:SetWatermark(estado) fim,
        })

        local configDropdown = uiSection:AddDropdown({ Title = "Config List", Flag = "Config_List" })

 função local RefreshConfigs()
            configDropdown:Clear()
            configDropdown:AddOption(cfg:GetConfigList(folderPath))
 fim
        RefreshConfigs()

 localNomeConfigInput = uiSection:AddInput({ Title = "Config Name" })
 configNameInput:Tooltip("Nomeie sua configuração para salvar ou carregar")

        uiSection:AddButton({
 Título = "Salvar",
            Callback = function()
                cfg:SaveConfig(folderPath, configNameInput.Default)
 cfg:Notify({ texto = "Salvo: ".. configNameInput.Default, Color = Color3.fromRGB(0,255,0) })
                RefreshConfigs()
 fim,
        })

        uiSection:AddButton({
 Título = "Load",
            Callback = function()
                cfg:LoadConfig(folderPath, configDropdown.Default)
 cfg:Notify({ text = "loaded: ".. configDropdown.Default, Color = Color3.fromRGB(0,200,255) })
                task.wait(0.1); RefreshConfigs()
 fim,
        })

        uiSection:AddButton({
 Título = "Delete",
            Callback = function()
                cfg:DeleteConfig(folderPath, configDropdown.Default)
 cfg:Notify({ texto = "deleted: ".. configDropdown.Default, Color = Color3.fromRGB(255,60,60) })
                RefreshConfigs()
 fim,
        })

        uiSection:AddButton({ Title = "Refresh List", Callback = RefreshConfigs })
 fim

    IsFirstTab = true
    return setmetatable(cfg, Library)
fim

function Library:AddTab(config)
 config = config ou {}

 aba local = {
 Title = Renderer.Coerce(config. Title, "Tab", "string", false),
 Selected = Renderer.Coerce(config. Selected, false, "boolean", false),
        SideColumns = {},
    }

    local TabButton = Renderer:Create("TextButton", {
        AutomaticSize    = Enum.AutomaticSize.X,
        BackgroundColor3 = "TabBackground",
        BorderSizePixel  = 0,
        AutoButtonColor  = false,
 Tamanho = UDim2.new(0, 0, 1, 0),
 Pai = Tab Bar,
    })

 local TabIndicator = Renderizador:Create("Frame", {
        BackgroundColor3 = "TabUnselected",
        BorderMode       = Enum.BorderMode.Inset,
        BorderSizePixel  = 0,
 Posição = UDim2.new(0, 0, 1, 0),
 Tamanho = UDim2.new(1, 4, 0, 2),
 Pai = TabButton,
    })

 Renderizador:Create("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(255,255,255)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(120,120,120)),
        }),
 Rotação = -90,
 Pai = TabButton,
    })

    local TabLabel = Renderer:Create("TextLabel", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
        TextColor3       = "TextDark",
        TextSize         = 14,
 Texto = tabulação. Título,
        AutomaticSize    = Enum.AutomaticSize.X,
 TransparênciaBackgroundT= 1,
        BorderSizePixel  = 0,
 Posição = UDim2.new(0, 2, 0, 0),
 Tamanho = UDim2.new(1, 0, 1, 0),
 Pai = TabButton,
    })

    local Page = Renderer:Create("ScrollingFrame", {
 Transparência de Fundo = 0,
        AutomaticCanvasSize    = Enum.AutomaticSize.Y,
        CanvasSize             = UDim2.new(),
        ScrollBarImageColor3   = "Accent",
        ScrollBarThickness     = 4,
        ScrollingDirection     = Enum.ScrollingDirection.Y,
 Ativo = verdadeiro,
 Visível = falso,
        BackgroundColor3       = "Background",
        BorderMode             = Enum.BorderMode.Inset,
        BorderSizePixel        = 0,
 Posição = UDim2.new(0, 1, 0, 0),
 Tamanho = UDim2.new(1, -2, 1, -2),
 Pai = PageFrame,
    })

 colunas locais = {}
 para _ = 1, 3 do
 col local = Renderer:Create("Frame", {
 TransparênciaBackgroundT= 1,
            BackgroundColor3       = "Background",
            BorderSizePixel        = 0,
 Tamanho = UDim2.new(0.326, 0, 1, 0),
 Pai = Página,
        })
 Renderizador:Create("UIListLayout", {
            Padding             = UDim.new(0, 10),
            HorizontalAlignment = Enum.HorizontalAlignment.Center,
            SortOrder           = Enum.SortOrder.LayoutOrder,
 Pai = col,
        })
 colunas[#columns+1] = col
 fim

 Renderizador:Create("UIListLayout", {
        Padding             = UDim.new(0, 8),
        FillDirection       = Enum.FillDirection.Horizontal,
        HorizontalAlignment = Enum.HorizontalAlignment.Center,
        SortOrder           = Enum.SortOrder.LayoutOrder,
 Pai = Página,
    })

 tab. SideColumns = { Left = columns[1], Middle = columns[2], Right = columns[3] }

 aba função:SetSelected(state)
        task.spawn(function()
 eu. Selecionado = estado
 Renderizador:Fade (Página, estado)

 indicadorColorLocal = estado e Theme.Accent ou Theme.TabUnselected
            TweenService:Create(TabIndicator, TweenInfo.new(0.4, Enum.EasingStyle.Exponential), {
                BackgroundColor3 = indicatorColor,
 }):P lay()
 Renderer:TrackProperty(TabIndicator, "BackgroundColor3", estado e "Accent" ou "TabUnselected")

 locallabelColor = estado e Theme.Accent ou Theme.TextDark
            TweenService:Create(TabLabel, TweenInfo.new(0.4, Enum.EasingStyle.Exponential), {
                TextColor3 = labelColor,
 }):P lay()
 Renderer:TrackProperty(TabLabel, "TextColor3", estado e "Accent" ou "TextDark")
 fim)
 fim

 se IsFirstTab então
        IsFirstTab = false
        tab:SetSelected(true)
    end

 Renderizador:Connect(TabButton.MouseButton1Down, function()
 se não for tab. Selecionado então
            tab:SetSelected(true)
 para _, outro em pares(self. TabList) fazer
 se é que outros. Selecionada e outra aba ~= então
                    other:SetSelected(false)
 fim
 fim
 fim
 fim)

 eu. TabList[#self. TabList+1] = tab
    return setmetatable(tab, TabMeta)
fim

function TabMeta:AddGroupBox(config)
 config = config ou {}

 Seção local = {
 Title = config. Título ou "Seção",
 Side = configuração. Side,
 SectionFrame = zero,
    }

 local isIgnored = config. Ignorar == verdade
 pai local = self.frame
 ou (seção. Lado == "Esquerda" e eu. SideColumns.Left)
 ou (seção. Lado == "Meio" e eu. SideColumns.Middle)
 ou (seção. Lado == "Certo" e eu. SideColumns.Right)
 ou eu mesmo. SideColumns.Left

    local frame = Renderer:Create("Frame", {
        AutomaticSize    = Enum.AutomaticSize.Y,
        BackgroundColor3 = "SectionBackground",
        BorderSizePixel  = 0,
 Visível = não éIgnorado,
 Nome = "SectionFrame",
        AnchorPoint      = Vector2.new(0.5, 0),
 Posição = UDim2.new(0.5, 0, 1, 10),
 Size = isIgnored e UDim2.new(0, 200, 0, 0) ou UDim2.new(1, 0, 0, 0),
 Pai = pai,
    })

 seção. SectionFrame = frame
 Renderizador:Create("UIStroke", { Color = "Outline", Parent = frame })

 local titleLabel = Renderizador:Create("TextLabel", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
        RichText         = true,
 Texto = seção. Título,
        TextColor3       = "TextLight",
        TextSize         = 13,
        BorderSizePixel  = 0,
        BackgroundColor3 = "SectionBackground",
 TextoYAlignment = Enum.TextYAlignment.Top,
        AnchorPoint      = Vector2.new(0, 0.5),
 TransparênciaBackgroundT= 1,
 Posição = UDim2.new(0, 4, 0.0144, 0),
 Tamanho = UDim2.new(1, 0, 0, 18),
 Pai = quadro,
    })

 Renderizador:Create("Frame", {
        AnchorPoint      = Vector2.new(0, 1),
        BackgroundColor3 = "Outline",
        BorderSizePixel  = 0,
 Posição = UDim2.new(0, 0, 1, 0),
 Tamanho = UDim2.new(1, 0, 0, 3),
 Pai = títuloRótulo,
    })

 Renderizador:Create("UIListLayout", {
        Padding             = UDim.new(0, 10),
        HorizontalAlignment = Enum.HorizontalAlignment.Center,
        SortOrder           = Enum.SortOrder.LayoutOrder,
 Pai = quadro,
    })
 Renderizador:Create("UIPadding", { PaddingBottom = UDim.new(0,4), Pai = quadro })

    section.sectionframe = frame

    return setmetatable(section, SectionMeta)
end

function SectionMeta:AddToggle(config)
    config = config or {}
    local el = Renderer.Proxify({
        Title    = config.Title    or "Toggle",
        Flag     = config.Flag     or config.Title or "Toggle",
        Default  = config.Default  ~= nil and config.Default or false,
        Callback = config.Callback or function() end,
        Risky    = config.Risky    or false,
    })

    local row = Renderer:Create("Frame", {
        BackgroundTransparency = 1,
        BorderSizePixel        = 0,
        BackgroundColor3       = "SectionBackground",
        Size                   = UDim2.new(1, 0, 0, 12),
        Parent                 = self.sectionframe,
    })

    local indicator = Renderer:Create("Frame", {
        BackgroundColor3 = "Accent",
        BorderSizePixel  = 0,
        Size             = UDim2.new(0, 12, 0, 12),
        Parent           = row,
    })

    Renderer:Create("TextLabel", {
        FontFace         = Font.fromEnum(Enum.Font.Code),
 TextColor3 = el. Risky e "TextRisky" ou "TextLight",
        TextSize         = 14,
 Texto = el. Título,
        TextXAlignment   = Enum.TextXAlignment.Left,
 TransparênciaBackgroundT= 1,
        BorderSizePixel  = 0,
 Posição = UDim2.new(1, 6, 0, 0),
 Tamanho = UDim2.new(0, 100, 1, 0),
 Pai = indicador,
    })

    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 hitbox local = Renderer:Create("TextButton", {
        FontFace         = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
        TextSize         = 14, Text = "",
 TransparênciaBackgroundT= 1,
        BorderSizePixel  = 0,
 Tamanho = UDim2.new(1, 0, 1, 0),
 Pai = linha,
    })

    Renderer:Connect(el:GetPropertyChangedSignal("Default"), function(state)
 Library.Flags[el. Bandeira] = estado
 cor local = estado e Theme.Accent ou Theme.ComponentBackground
 TweenService:Create(indicator, TweenInfo.new(0.8, Enum.EasingStyle.Exponential), { BackgroundColor3 = color }):P lay()
 Renderer:TrackProperty(indicator, "BackgroundColor3", estado e "Accent" ou "ComponentBackground")
 El. Callback(estado)
 fim)

 Renderizador:Connect(hitbox. MouseButton1Down, função()
 El. Default = não el. Padrão
 fim)

 function el:Tooltip(text) Renderer:AddTooltip(text, hitbox, MainFrame) fim
 function el:OnChanged(fn) fn(el. Padrão) fim

 El. Padrão = el. Padrão
    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddSlider(config)
 config = config ou {}
    local el = Renderer.Proxify({
 Title = config. Título ou "Slider",
 Flag = config. Flag ou config. Título ou "Slider",
 Min = config. Min ou 0,
 Max = config. Máximo ou 100,
 Padrão = config. Padrão ou 0,
 Incremento = config. Incremento ou 1,
 Callback = config. Callback ou função() fim,
    })
 Passo local = 1 / EL. Incremento

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundT= 1,
        BorderSizePixel        = 0,
        BackgroundColor3       = "SectionBackground",
 Tamanho = UDim2.new(1, 0, 0, 18),
 Pai = auto.quadro-seção,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 faixa local = Renderizador:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
 preenchimento local = Renderizador:Create("Frame", { BackgroundColor3 = "Accent", BorderSizePixel = 0, Size = UDim2.new(0,0,1,0), Pai = faixa })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), Parent = fill })

    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 TextColor3 = "TextLight", TextSize = 14, Text = el. Título,
        TextXAlignment = Enum.TextXAlignment.Left,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Tamanho = UDim2.new(0, 50, 1, 0), Pai = preenchimento,
    })

 Renderizador:Create("Frame", {
        AnchorPoint = Vector2.new(1,0), BorderSizePixel = 0,
        BackgroundColor3 = "White", Position = UDim2.new(1,0,0,0),
 Tamanho = UDim2.new(0,3,1,0), Pai = preenchimento,
    })

 localValueLabel = Renderizador:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
        TextColor3 = "TextLight", TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Right,
        AnchorPoint = Vector2.new(1,0), BackgroundTransparency = 1, BorderSizePixel = 0,
 Posição = UDim2.new(1,0,0,0), Tamanho = UDim2.new(0.0255, 50, 1, 0), Pai = faixa,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = valueLabel })

 hitbox local = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 TamanhoTextoT= 14, Texto = "", TransparênciaBackgroundTool = 1, TamanhoBordaPixel = 0,
 Tamanho = UDim2.new(1,0,1,0), Pai = faixa,
    })

    Renderer:Connect(el:GetPropertyChangedSignal("Default"), function(val)
 Library.Flags[el. Bandeira] = val
 local clamped = math.clamp(math.round(val * step) / step, el. Min, el. Max)
        valueLabel.Text = tostring(val)
 PCT local = 1 - (EL. Max - val) / (el. Max - el. Min)
 TweenService:Create(fill, TweenInfo.new(0.2, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), { Size = UDim2.new(pct, 0, 1, 0) }):P lay()
 El. Callback (clamped)
 fim)

 El. Padrão = el. Padrão

 função local UpdateFromMouse()
 local pct = math.clamp(Mouse.X - preenchimento. AbsolutePosition.X, 0, faixa. AbsoluteSize.X) / faixa. AbsoluteSize.X
 El. Default = math.clamp(math.floor((el. Min + (el. Max - el. Min) * pct) * step) / step, el. Min, el. Max)
 fim

 Renderizador:Connect(hitbox. MouseButton1Down, função()
 enquanto UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) faz
            task.wait(); UpdateFromMouse()
 fim
 fim)

 function el:OnChanged(fn) fn(el. Padrão) fim

    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddButton(config)
 config = config ou {}
    local el = {
 Title = config. Título ou "Botão",
 Callback = config. Callback ou função() fim,
    }

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 TextColor3 = "TextLight", TextSize = 14, Text = el. Título,
 BackgroundTransparency = 1, BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Pai = bg,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = bg })

 hitbox local = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 TamanhoTextoT= 14, Texto = "", TransparênciaBackgroundTool = 1, TamanhoBordaPixel = 0,
 Tamanho = UDim2.new(1,0,1,0), Pai = bg,
    })

 Renderizador:Connect(hitbox. MouseButton1Down, função()
 Renderizador:Ripple(bg, Mouse.X, Mouse.Y)
 El. Callback()
 fim)

 function el:Tooltip(text) Renderer:AddTooltip(text, hitbox, MainFrame) fim

    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddLabel(config)
 config = config ou {}
 local el = { Text = config. Texto ou "Rótulo" }

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })
 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
        TextColor3 = "TextLight", TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left,
 Texto = el. Texto, TransparênciaFundo = 1, BordaTamanhoPixel = 0, Tamanho = UDim2.new(1,0,1,0), Pai = bg,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = bg })

    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddLine()
 Renderizador:Create("Frame", {
        BackgroundTransparency = 0, BorderSizePixel = 0,
 BackgroundColor3 = "Acento",
 Tamanho = UDim2.new(1, -12, 0, 2), Pai = auto.sectionframe,
    })
    return {}
fim

function SectionMeta:AddInput(config)
 config = config ou {}
    local el = Renderer.Proxify({
 Title = config. Título ou "Entrada",
 PlaceholderText = config. PlaceholderText ou "Digite aqui...",
 Flag = config. Flag ou config. Título ou "Entrada",
 Padrão = config. Padrão ou "",
 Callback = config. Callback ou função() fim,
    })

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
 Renderizador:Create("UIPadding", { PaddingLeft = UDim.new(0,4), Parent = bg })

 local titleLabel = Renderizador:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 Texto = el. Title..":", TextColor3 = "TextLight", TextSize = 14,
 Tamanho = UDim2.fromScale(0,1), AutomaticSize = Enum.AutomaticSize.X,
        TextXAlignment = Enum.TextXAlignment.Left,
 BackgroundTransparency = 1, BorderSizePixel = 0, Pai = bg,
    })

 localTextBox = Renderer:Create("TextBox", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 PlaceholderColor3 = "TextDark", PlaceholderText = el. PlaceholderText,
 Texto = el. Padrão, Cor do Texto = "Acento", TamanhoTexto = 14,
        TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left,
 Ativo = true, BackgroundTransparency = 1, BorderSizePixel = 0,
 AnchorPoint = vector2.new(0,0), posição = UDim2.new(1,4,0,0),
 Selecionável = true, Tamanho = UDim2.new(1,0,1,0), Pai = LabelTitle,
    })

    Renderer:Connect(el:GetPropertyChangedSignal("Default"), function(text)
 Library.Flags[el. Flag] = texto
 textBox.Text = texto
 El. Callback(texto)
 fim)
 Renderizador:Connect(textBox.FocusLost, function() el. Padrão = textBox.Text end)

    function el:Tooltip(text) Renderer:AddTooltip(text, row, MainFrame) end
 function el:OnChanged(fn) fn(el. Padrão) fim

    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddDropdown(config)
 config = config ou {}
    local el = Renderer.Proxify({
 Title = config. Título ou "Menu Suspenso",
 Flag = config. Flag ou config. Título ou "Menu Suspenso",
 Opções = configuração. Opções ou {},
 Padrão = config. Default ou (config. Opções e configuração. Opções[1]) ou "",
 Callback = config. Callback ou função() fim,
 Aberto = falso,
    })

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = bg })

    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 TextColor3 = "TextLight", Text = el. Título, TamanhoTextoT= 14,
        TextXAlignment = Enum.TextXAlignment.Left,
 BackgroundTransparency = 1, BorderSizePixel = 0, Size = UDim2.new(0,50,1,0), Pai = bg,
    })

    local arrowLabel = Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 Texto = "▼", Cor do Texto = "Acento", TamanhoTexto = 14,
        TextXAlignment = Enum.TextXAlignment.Right, AnchorPoint = Vector2.new(1,0),
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(1,0,0,0), Tamanho = UDim2.new(0,14,1,0), Pai = bg,
    })

 localSelectedLabel = Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
        TextColor3 = "TextDark", TextSize = 14,
        AnchorPoint = Vector2.new(1,0), TextXAlignment = Enum.TextXAlignment.Right,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        TextTruncate = Enum.TextTruncate.AtEnd,
 Posição = UDim2.new(1,-16,0,0), Tamanho = UDim2.new(0,50,1,0), Pai = bg,
    })

 localListContainer = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 Texto = "", TamanhoTextoTexto = 14, AutoButtonColor = false,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(0,-4,1,0), Tamanho = UDim2.new(1,8,0,100),
 Visível = falso, ZIndex = 2, Pai = bg,
    })

 localListScroll = Renderizador:Create("ScrollingFrame", {
        AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(),
        ScrollBarImageColor3 = "Accent", ScrollBarThickness = 4,
        ScrollingDirection = Enum.ScrollingDirection.Y, Active = true,
        BackgroundColor3 = "ComponentBackground", BackgroundTransparency = 0,
        BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), ZIndex = 2, Parent = listContainer,
    })
    Renderer:Create("UIListLayout", { HorizontalAlignment = Enum.HorizontalAlignment.Center, SortOrder = Enum.SortOrder.LayoutOrder, Parent = listScroll })

 hitbox local = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 TamanhoTextoT= 14, Texto = "", TransparênciaBackgroundTool = 1, TamanhoBordaPixel = 0,
 Tamanho = UDim2.new(1,0,1,0), Pai = bg,
    })

    function el:AddOption(opts)
 se type(opts) ~= "table" então retorne end
 para _, opt in pairs(opts) faça
            local btn = Renderer:Create("TextButton", {
                FontFace = Font.fromEnum(Enum.Font.Code),
 Texto = tostring(opt), TextColor3 = "TextLight", TextSize = 14,
                Name = tostring(opt), BackgroundColor3 = "DropdownOptionBg",
                TextXAlignment = Enum.TextXAlignment.Left,
 Ativo = false, TransparênciaBackgroundTool = 0, BorderSizePixel = 0,
 Selecionável = false, Tamanho = UDim2.new(1,0,0,20), ZIndex = 3, Pai = listScroll,
            })
            Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), Parent = btn })
 Renderizador:Connect(btn. MouseButton1Down, function() el. Padrão = opt end)
 fim
 fim

    function el:Clear()
 for _, c em pares(listScroll:GetChildren()) faça
 se c:IsA("TextButton") então c:Destroy() end
 fim
 table.clear(el. Opções)
 El. Padrão = ""
 fim

    Renderer:Connect(el:GetPropertyChangedSignal("Default"), function(val)
 Library.Flags[el. Bandeira] = val
        selectedLabel.Text = tostring(val)
 El. Callback(val)
 for _, c em pares(listScroll:GetChildren()) faça
 se c:IsA("TextButton") então
                local isSelected = c.Name == val
                TweenService:Create(c, TweenInfo.new(0.8, Enum.EasingStyle.Exponential), {
 TextColor3 = isSelected e Theme.Accent ou Theme.TextLight,
 }):P lay()
 fim
 fim
 fim)

    Renderer:Connect(el:GetPropertyChangedSignal("Opened"), function(state)
 arrowLabel.Text = estado e "▲" ou "▼"
 listContainer.Visible = estado
 se estado então Library.OpenDropdowns[listContainer] = true
        else           Library.OpenDropdowns[listContainer] = nil end
 fim)

 Renderizador:Connect(hitbox. MouseButton1Down, função()
 se não for Renderer:MouseOverOpenElement() então
 El. Aberto = não el. Aberto
 fim
 fim)

    Renderer:Connect(UserInputService.InputBegan, function(input)
 se for input. UserInputType == Enum.UserInputType.MouseButton1 então
            local pos  = listContainer.AbsolutePosition
 tamanho local = listContainer.AbsoluteSize
 se Mouse.X < pos. X ou Mouse.X > pos. X+size. X
 ou Mouse. Y < pos. Y-21 ou Mouse.Y > pos. Y+size. Então Y
 El. Aberto = falso
 fim
 fim
 fim)

 function el:Tooltip(text) Renderer:AddTooltip(text, hitbox, MainFrame) fim
 function el:OnChanged(fn) fn(el. Padrão) fim

 el:AddOption(el. Opções)
 El. Padrão = el. Padrão
    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddMultiDropdown(config)
 config = config ou {}
    local el = Renderer.Proxify({
 Title = config. Título ou "MultiDropdown",
 Flag = config. Flag ou config. Título ou "MultiDropdown",
 Opções = configuração. Opções ou {},
 Padrão = config. Padrão ou {},
 Callback = config. Callback ou função() fim,
 Aberto = falso,
 Valor = zero,
        IsMultiDropdown = true,
    })

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = bg })

    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 TextColor3 = "TextLight", Text = el. Título, TamanhoTextoT= 14,
        TextXAlignment = Enum.TextXAlignment.Left,
 BackgroundTransparency = 1, BorderSizePixel = 0, Size = UDim2.new(0,50,1,0), Pai = bg,
    })

    local arrowLabel = Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 Texto = "▼", Cor do Texto = "Acento", TamanhoTexto = 14,
        TextXAlignment = Enum.TextXAlignment.Right, AnchorPoint = Vector2.new(1,0),
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(1,0,0,0), Tamanho = UDim2.new(0,14,1,0), Pai = bg,
    })

 localSelectedLabel = Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
        TextColor3 = "TextDark", TextSize = 14,
        AnchorPoint = Vector2.new(1,0), TextXAlignment = Enum.TextXAlignment.Right,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        TextTruncate = Enum.TextTruncate.AtEnd,
 Posição = UDim2.new(1,-16,0,0), Tamanho = UDim2.new(0,50,1,0), Pai = bg,
    })

 localListContainer = Renderer:Create("TextButton", {
 Texto = "", TamanhoTextoTexto = 14, AutoButtonColor = false,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(0,-4,1,0), Tamanho = UDim2.new(1,8,0,100),
 Visível = falso, ZIndex = 2, Pai = bg,
    })

 localListScroll = Renderizador:Create("ScrollingFrame", {
        AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(),
        ScrollBarImageColor3 = "Accent", ScrollBarThickness = 4,
        ScrollingDirection = Enum.ScrollingDirection.Y, Active = true,
        BackgroundColor3 = "ComponentBackground", BackgroundTransparency = 0,
        BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), ZIndex = 2, Parent = listContainer,
    })
    Renderer:Create("UIListLayout", { HorizontalAlignment = Enum.HorizontalAlignment.Center, SortOrder = Enum.SortOrder.LayoutOrder, Parent = listScroll })

 hitbox local = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 TamanhoTextoT= 14, Texto = "", TransparênciaBackgroundTool = 1, TamanhoBordaPixel = 0,
 Tamanho = UDim2.new(1,0,1,0), Pai = bg,
    })

 função local RefreshColors()
 for _, c em pares(listScroll:GetChildren()) faça
 se c:IsA("TextButton") então
 local isSelected = table.find(el. Padrão, c.Name) ~= zero
                TweenService:Create(c, TweenInfo.new(0.8, Enum.EasingStyle.Exponential), {
 TextColor3 = isSelected e Theme.Accent ou Theme.TextLight,
 }):P lay()
 fim
 fim
 selectedLabel.Text = table.concat(el. Padrão, ", ")
 El. Callback (el. Padrão)
 Library.Flags[el. Flag] = el. Padrão
 fim

    function el:AddOption(opts)
 se typeof(opts) ~= "table" então retorne end
 para _, opt in pairs(opts) faça
            local btn = Renderer:Create("TextButton", {
                FontFace = Font.fromEnum(Enum.Font.Code),
 Texto = tostring(opt), TextColor3 = "TextLight", TextSize = 14,
                Name = tostring(opt), BackgroundColor3 = "DropdownOptionBg",
                TextXAlignment = Enum.TextXAlignment.Left,
 Ativo = false, TransparênciaBackgroundTool = 0, BorderSizePixel = 0,
 Selecionável = false, Tamanho = UDim2.new(1,0,0,20), ZIndex = 3, Pai = listScroll,
            })
            Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), Parent = btn })
 Renderizador:Connect(btn. MouseButton1Down, function() el. Valor = extremidade optativa)
 fim
 fim

    function el:Clear()
 for _, c em pares(listScroll:GetChildren()) faça
 se c:IsA("TextButton") então c:Destroy() end
 fim
 table.clear(el. Opções)
 El. Padrão = {}
 fim

    Renderer:Connect(el:GetPropertyChangedSignal("Value"), function(val)
 local idx = table.find(el. Padrão, val)
 se não for idx, então table.remove(el. Padrão, idx)
 else table.insert(el. Padrão, val) fim
        RefreshColors()
 fim)

    Renderer:Connect(el:GetPropertyChangedSignal("Opened"), function(state)
 arrowLabel.Text = estado e "▲" ou "▼"
 listContainer.Visible = estado
 fim)

 Renderizador:Connect(hitbox. MouseButton1Down, função()
 El. Aberto = não el. Aberto
 fim)

 function el:Tooltip(text) Renderer:AddTooltip(text, hitbox, MainFrame) fim
 function el:OnChanged(fn) fn(el. Padrão) fim

 el:AddOption(el. Opções)
 para _, v em pares(el. Padrão) faça o el. Valor = extremidade v
    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddColorPicker(config)
 config = config ou {}
    local el = Renderer.Proxify({
 Title = config. Título ou "Selector de Cor",
 Flag = config. Flag ou config. Título ou "ColorPicker",
 Padrão = config. Padrão ou Cor3.fromRGB(244,244,244),
 Callback = config. Callback ou função() fim,
        IsColorPicker = true,
    })

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = bg })
    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 TextColor3 = "TextLight", TextSize = 14, Text = el. Título,
        TextXAlignment = Enum.TextXAlignment.Left,
 BackgroundTransparency = 1, BorderSizePixel = 0, Size = UDim2.new(0,50,1,0), Pai = bg,
    })

 swatch local = Renderer:Create("TextButton", {
        AnchorPoint = Vector2.new(1,0.5), AutoButtonColor = false, Text = "",
 BackgroundColor3 = el. Padrão, BorderSizePixel = 0,
 Posição = UDim2.new(1,0,0,5,0), Tamanho = UDim2.new(0,30,1,-6),
 ZIndex = 1, Pai = bg,
    })
 Renderizador:Create("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Color3.fromRGB(255,255,255)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(180,180,180)),
 }), Rotação = -90, Pai = amostra,
    })

    local pickerContainer = Renderer:Create("TextButton", {
 Texto = "", TextSize = 14, Visível = falso,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(1.09,0,0.167,0), Tamanho = UDim2.new(0,167,0,142),
 ZIndex = 2, Pai = bg,
    })

    local pickerBg = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), ZIndex = 3, Parent = pickerContainer })
    Renderer:Create("UIPadding", { PaddingBottom = UDim.new(0,8), PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,8), Parent = pickerBg })

    local svGrad = Renderer:Create("ImageButton", {
 Imagem = "rbxassetid://11970108040", BackgroundColor3 = el. Padrão,
 BorderSizePixel = 0, Posição = UDim2.new(0,0,0.076,0),
 Tamanho = UDim2.new(0,132,0,119), ZIndex = 3, Pai = pickerBg,
    })

    local svHandle = Renderer:Create("Frame", {
 BackgroundColor3 = "Branco", BackgroundTransparency = 1,
        ClipsDescendants = true, Position = UDim2.new(0.961,0,0.0187,0),
 Size = UDim2.new(0,8,0,8), ZIndex = 3, Pai = svGrad,
    })
    Renderer:Create("UIStroke", { Color = "White", Parent = svHandle })
 Renderizador:Create("UICorner", { CornerRadius = UDim.new(1,0), Parent = svHandle })

 hueBar local = Renderizador:Create("ImageButton", {
 Imagem = "rbxassetid://11970136481", AnchorPoint = Vector2.new(1,0),
 BorderSizePixel = 0, Posição = UDim2.new(1,0,0.076,0),
 Size = UDim2.new(0,16,0,119), ZIndex = 3, Pai = pickerBg,
    })

 local hueHandle = Renderizador:Create("Frame", {
 AnchorPoint = Vector2.new(0.5,0), BackgroundColor3 = el. Padrão,
        ClipsDescendants = true, Position = UDim2.new(0.5,0,-0.014,0),
 Tamanho = UDim2.new(1.36,0,0.0203,0), ZIndex = 3, Pai = hueBar,
    })

 hitbox local = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 TamanhoTextoT= 14, Texto = "", TransparênciaBackgroundTool = 1, TamanhoBordaPixel = 0,
 Tamanho = UDim2.new(1,0,1,0), ZIndex = 2, Pai = bg,
    })

 local h, s, v = el. Padrão:ToHSV()

 função local Refresh()
        local c3 = Color3.fromHSV(h, s, v)
 Swatch. BackgroundColor3 = c3
        hueHandle.Position        = UDim2.new(0.5,0,h,0)
        svGrad.BackgroundColor3   = Color3.fromHSV(h,1,1)
        svHandle.Position         = UDim2.new(s,0,1-v,0)
 Library.Flags[el. Flag] = ColorToHSVString(c3)
 El. Callback(c3)
 fim

    Renderer:Connect(el:GetPropertyChangedSignal("Default"), function(c3)
 se typeof(c3) ~= "Color3" então retorne end
        task.spawn(function()
            h, s, v = c3:ToHSV()
            Refresh()
 fim)
 fim)

 Renderizador:Connect(hitbox. MouseButton1Click, function()
 se não for Renderer:MouseOverOpenElement() então
            local visible = not pickerContainer.Visible
            pickerContainer.Visible = visible
 se visível, então Library.OpenDropdowns[pickerContainer] = true
            else             Library.OpenDropdowns[pickerContainer] = nil end
 fim
 fim)

 Renderizador:Connect(svGrad.MouseButton1Down, function()
 enquanto UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) faz
            task.wait()
            s = math.clamp(Mouse.X - svGrad.AbsolutePosition.X, 0, svGrad.AbsoluteSize.X) / svGrad.AbsoluteSize.X
            v = 1 - math.clamp(Mouse.Y - svGrad.AbsolutePosition.Y, 0, svGrad.AbsoluteSize.Y) / svGrad.AbsoluteSize.Y
            Refresh()
 fim
 fim)

 Renderizador:Connect(hueBar.MouseButton1Down, function()
 enquanto UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) faz
            task.wait()
            h = math.clamp(Mouse.Y - hueBar.AbsolutePosition.Y, 0, hueBar.AbsoluteSize.Y) / hueBar.AbsoluteSize.Y
            Refresh()
 fim
 fim)

 function el:Tooltip(text) Renderer:AddTooltip(text, hitbox, MainFrame) fim
 function el:OnChanged(fn) fn(swatch. BackgroundColor3) fim

 El. Padrão = el. Padrão
    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

function SectionMeta:AddKeyPicker(config)
 config = config ou {}
    local el = Renderer.Proxify({
 Title = config. Título ou "Key Picker",
 Flag = config. Flag ou config. Título ou "KeyPicker",
 Padrão = config. Padrão ou "Q",
 Modo = config. Modo ou "Toggle",
 Valor = config. Valor ~= zero e config. Valor ou falso,
 Callback = config. Callback ou função() fim,
    })

 local isListening = falso
 local isHeld = falso
 local toggleState = el. Valor
 local isHoldMode = el. Modo == "Segurar"
 local isTogMode = el. Modo == "Toggle"

 linha local = Renderizador:Create("Frame", {
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
        BackgroundColor3 = "SectionBackground",
 Tamanho = UDim2.new(1,0,0,18), Pai = auto.sectionframe,
    })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,6), PaddingRight = UDim.new(0,6), Parent = row })

 bg local = Renderer:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, Size = UDim2.new(1,0,1,0), Parent = linha })
    Renderer:Create("UIPadding", { PaddingLeft = UDim.new(0,4), PaddingRight = UDim.new(0,4), Parent = bg })

    local keyLabel = Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
        TextColor3 = "TextDark", TextSize = 14, RichText = true,
        TextXAlignment = Enum.TextXAlignment.Right, AnchorPoint = Vector2.new(1,0),
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(1,0,0,0), Tamanho = UDim2.new(0.0255,50,1,0), Pai = bg,
    })

    Renderer:Create("TextLabel", {
        FontFace = Font.fromEnum(Enum.Font.Code),
 TextColor3 = "TextLight", TextSize = 14, Text = el. Título,
        TextXAlignment = Enum.TextXAlignment.Left,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Tamanho = UDim2.new(0,50,1,0), Pai = bg,
    })

 hitbox local = Renderer:Create("TextButton", {
        FontFace = Font.new("rbxasset://fonts/families/SourceSansPro.json"),
 TamanhoTextoT= 14, Texto = "", TransparênciaBackgroundTool = 1, TamanhoBordaPixel = 0,
 Tamanho = UDim2.new(1,0,1,0), Pai = bg,
    })

 localmodePopup = Renderer:Create("TextButton", {
 Texto = "", ZIndex = 2, Visível = falso,
 TransparênciaBackgroundFrame = 1, BorderSizePixel = 0,
 Posição = UDim2.new(1,10,0,0), Tamanho = UDim2.new(0,71,0,43), Pai = bg,
    })
 localModeBg = Renderizador:Create("Frame", { BackgroundColor3 = "ComponentBackground", BorderSizePixel = 0, ZIndex = 3, Size = UDim2.new(1,0,1,0), Parent = modePopup })
    Renderer:Create("UIListLayout", { Padding = UDim.new(0,6), SortOrder = Enum.SortOrder.LayoutOrder, VerticalAlignment = Enum.VerticalAlignment.Center, Parent = modeBg })

 função local SetMode(mode)
 El. Modo = modo
 isHoldMode = modo == "Hold"
 isTogMode = modo == "Alternar"
 for _, c em pares(modeBg:GetChildren()) faça
 se c:IsA("TextButton") então
 local isActive = c.Name == modo
 c.TextColor3 = isActive e Theme.Accent ou Theme.TextDark
 Renderer:TrackProperty(c, "TextColor3", isActive e "Accent" ou "TextDark")
 fim
 fim
 fim

 para _, modo em pares({ "Toggle", "Hold" }) faça
        local btn = Renderer:Create("TextButton", {
            FontFace = Font.fromEnum(Enum.Font.Code),
 Text = modo, TextColor3 = "TextDark", TextSize = 14,
 ZIndex = 3, Nome = modo, Transparência de Fundo = 1, TamanhoBordaPixel = 0,
 Size = UDim2.new(1,0,0,14), Pai = modeBg,
        })
 Renderizador:Connect(btn. MouseButton1Down, função()
 se não for isListening, então SetMode(mode) end
 fim)
 fim

 Renderizador:Connect(hitbox. MouseButton2Down, função()
 modePopup.Visible = não modePopup.Visible
 fim)

 Renderizador:Connect(hitbox. MouseButton1Click, function()
 se não for isListening, então
            isListening = true
            keyLabel.Text = "..."
 fim
 fim)

 função local IsKeyBlacklisted(keyCode)
 para _, k em ipairs(Library.BlacklistedKeys) faça
 se k == keyCode, então retorne true end
 fim
        return false
 fim
 função local IsMouseWhitelisted(inputType)
 para _, m em ipairs(Library.WhitelistedMouseButtons) faça
 se m == inputType então retorne true end
 fim
        return false
 fim

    Renderer:Connect(UserInputService.InputBegan, function(input)
 local keyName = entrada. KeyCode e input.KeyCode.Name
 local isActive = keyName == el. Default ou (input. UserInputType e input.UserInputType.Name == el. Padrão)

 se isActive e não isListening, então
 se isHoldMode então
 isHeld = true; El. Valor = verdadeiro; El. Callback (true)
 elseif isTogMode então
 toggleState = não toggleState
 El. Value = toggleState; El. Callback(toggleState)
 fim
 elseif isListening então
 Capturado Local = Zero
 se for input. KeyCode e não IsKeyBlacklisted(input. KeyCode) então
 capturado = entrada. KeyCode
 Outro input. UserInputType e IsMouseWhitelisted(input. UserInputType) então
 capturado = entrada. UserInputType
 fim
 se capturado então
                isListening  = false
 El. Padrão = capturado. Nome
 fim
 fim
 fim)

    Renderer:Connect(el:GetPropertyChangedSignal("Default"), function(keyName)
 Library.Flags[el. Flag] = keyName
 enquanto task.wait() faz
 se não for isListening, então
 hex local = Theme.Accent:ToHex()
 local short = Library.ShortKeybindNames[keyName] ou keyName:upper()
 keyLabel.Text = ("<cor da fonte='#%s'>[ </font>%s<cor da fonte='#%s'> ]</font>"):format(hexadecimal, curto, hexadecimal)
 fim
 fim
 fim)

    Renderer:Connect(UserInputService.InputEnded, function(input)
 local isActive = entrada. KeyCode e input.KeyCode.Name == el. Padrão
 ou entrada. UserInputType e input.UserInputType.Name == el. Padrão
 se isActive e isHoldMode e isHeld então
 isHeld = false; El. Valor = false; El. Callback (falso)
 fim
 fim)

 SetMode(el. Mode)
 El. Padrão = el. Padrão

 function el:Tooltip(text) Renderer:AddTooltip(text, hitbox, MainFrame) fim

    Library.ElementList[#Library.ElementList+1] = el
 Devolva el
fim

-- Vitrine de componentes
local Window = Library:CreateWindow({
 Título = "Showcase",
 GameTitle = "Componentes da UI",
    TabStyle  = "Left",
})

Window:Watermark (nil, "Showcase", "0")
Window:SetWatermark(true)
Window:AddSettingsTab("showcase_cfg")

função local Say(texto)
    Window:Notify({ Text = text, Duration = 2 })
fim

local Tab = Window:AddTab({ Title = " Showcase " })

local Esquerda = Tabulação:AddGroupBox({ Título = "Alternar & Deslizadores", Lado = "Esquerda" })
local Mid   = Tab:AddGroupBox({ Title = "Dropdowns",         Side = "Middle" })
local Direita = Tab:AddGroupBox({ Título = "Outros Controles", Lado = "Direita" })

Left:AddLabel({ Text = "Toggles" })

Left:AddToggle({
 Título = "Toggle Básico",
 Bandeira = "Demo_Basic",
 Padrão = false,
 Callback = função(estado) Say("Basic Toggle: " .. tostring(estado)) fim,
})

Left:AddToggle({
 Título = "Ativado por Padrão",
 Bandeira = "Demo_OnByDefault",
 Padrão = verdadeiro,
 Callback = função(estado) print("Ativado por Padrão:", estado) fim,
})

local RiskyToggle = Left:AddToggle({
 Título = "Toggle Risky (vermelho)",
 Bandeira = "Demo_Risky",
 Padrão = false,
 Arriscado = verdadeiro,
 Callback = function(state) print("Risky Toggle:", state) fim,
})
RiskyToggle:Tooltip("Risky = true tinge o título de vermelho")

Left:AddLine()
Left:AddLabel({ Text = "Sliders" })

Left:AddSlider({
 Título = "Integer (0-100)",
 Bandeira = "Demo_SliderInt",
 Min = 0, Max = 100, Incremento = 1, Padrão = 50,
    Callback  = function(v) print("Integer slider:", v) end,
})

Left:AddSlider({
 Título = "Flutuar (0-1, passo 0.05)",
 Bandeira = "Demo_SliderFloat",
 Min = 0, Max = 1, Incremento = 0,05, Padrão = 0,5,
    Callback  = function(v) print("Float slider:", v) end,
})

Left:AddSlider({
 Título = "Wide (50-2000, passo 50)",
 Bandeira = "Demo_SliderWide",
 Min = 50, Max = 2000, Incremento = 50, Padrão = 1000,
    Callback  = function(v) print("Wide slider:", v) end,
})

Mid:AddLabel({ Text = "Single select" })

Mid:AddDropdown({
 Título = "Modo",
 Bandeira = "Demo_Mode",
 Opções = { "Fácil", "Normal", "Difícil", "Insano" },
 Padrão = "Normal",
    Callback = function(v) print("Mode:", v) end,
})

Mid:AddLine()
Mid:AddLabel({ Text = "Multi select" })

Mid:AddMultiDropdown({
 Título = "Características",
 Bandeira = "Demo_Features",
 Opções = { "Alpha", "Beta", "Gama", "Delta" },
 Padrão = { "Alpha", "Gamma" },
    Callback = function(selected) print("Features:", table.concat(selected, ", ")) end,
})

Mid:AddLine()
Mid:AddLabel({ Text = "Opções dinâmicas" })

local PlayerDropdown = Mid:AddDropdown({
 Título = "Players",
 Bandeira = "Demo_Players",
 Opções = {},
    Callback = function(v) print("Selected player:", v) end,
})

função local RefreshPlayers()
 nomes locais = {}
 for _, p em ipairs(Players:GetPlayers()) faça
 table.insert(nomes, p.Name)
 fim
    PlayerDropdown:Clear()
 PlayerDropdown:AddOption(nomes)
 se names[1] então PlayerDropdown.Default = names[1] end
fim
RefreshPlayers()

Mid:AddButton({
 Título = "Atualizar Jogadores",
    Callback = function()
        RefreshPlayers()
 Say("Lista de jogadores atualizada")
 fim,
})

Right:AddLabel({ Text = "Buttons" })

Right:AddButton({
 Título = "Mostrar Notificação",
    Callback = function()
        Window:Notify({ Text = "Hello from a button", Duration = 3, Color = Color3.fromRGB(0, 200, 255) })
 fim,
})

Right:AddButton({
 Título = "Imprimir Todas as Bandeiras",
    Callback = function()
 para flag, valor em pares (Library.Flags) faça
 print(flag, "=", typeof(value) == "table" e table.concat(value, "), ou tostring(value))
 fim
 Say("Flags impressas no console")
 fim,
})

Right:AddLine()
Right:AddLabel({ Text = "Seletores de teclas (clique e pressione uma tecla)" })

Right:AddKeyPicker({
 Título = "Tecla de Alternar",
 Bandeira = "Demo_KeyToggle",
 Padrão = "X",
 Modo = "Toggle",
 Callback = função(estado) print("Alternar estado da tecla:", estado) fim,
})

local HoldKey = Right:AddKeyPicker({
 Título = "Manter a tecla segura",
 Bandeira = "Demo_KeyHold",
 Padrão = "Z",
 Modo = "Segurar",
 Callback = função(estado) print ("Hold key state:", state) end,
})
HoldKey:Tooltip ("Ativo apenas enquanto a tecla estiver segurada")

Right:AddLine()
Right:AddLabel({ Text = "Cores & text" })

Right:AddColorPicker({
 Título = "Cor A",
 Bandeira = "Demo_ColorA",
 Padrão = Color3.fromRGB(255, 80, 80),
    Callback = function(c) print("Color A:", c) end,
})

Right:AddColorPicker({
 Título = "Cor B",
 Bandeira = "Demo_ColorB",
 Padrão = Color3.fromRGB(80, 160, 255),
    Callback = function(c) print("Color B:", c) end,
})

Right:AddInput({
 Título = "Entrada de Texto",
 Bandeira = "Demo_Text",
 Padrão = "",
 PlaceholderText = "digite algo",
    Callback        = function(text) print("Text input:", text) end,
})

Window:Notify({ Text = "Showcase loaded", Duration = 3 })# zv-ui
