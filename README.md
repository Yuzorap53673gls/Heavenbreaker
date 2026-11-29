      if not fxSaved then
        local q=nil
        pcall(function() q=settings().Rendering.QualityLevel end)
        fxSaved={shadow=L.GlobalShadows,diff=L.EnvironmentDiffuseScale,spec=L.EnvironmentSpecularScale,quality=q}
      end
      pcall(function()
        L.GlobalShadows=false
        L.EnvironmentDiffuseScale=0
        L.EnvironmentSpecularScale=0
        settings().Rendering.QualityLevel=1
      end)
    elseif fxSaved then
      pcall(function()
        L.GlobalShadows=fxSaved.shadow
        L.EnvironmentDiffuseScale=fxSaved.diff
        L.EnvironmentSpecularScale=fxSaved.spec
        if fxSaved.quality then settings().Rendering.QualityLevel=fxSaved.quality end
      end)
      fxSaved=nil
    end
  end
  FN.fpsBoost=fpsBoost

  --// TECLAS (somente atalhos de macro, sem menu de binds)
  local function keyOf(name,fallback)
    local ok,k=pcall(function() return KC[name] end)
    if ok and k then return k end
    return fallback
  end
  conn(UIS.InputBegan,function(i,gpe)
    if ST.cap or ST.drop then return end
    if i.UserInputType==EIT.Keyboard then
      local rk=keyOf(CFG.RecordKey,KC.F6)
      local pk=keyOf(CFG.PlayKey,KC.F7)
      if i.KeyCode==rk then record() return end
      if i.KeyCode==pk then play() return end
      if ST.rec then addStep(i.KeyCode.Name) end
    elseif i.UserInputType==EIT.Touch and ST.rec then
      addStep("M1")
    end
  end)
  conn(UIS.JumpRequest,function()
    if CFG.InfJump then
      local h=hum()
      if h then pcall(function() h:ChangeState(Enum.HumanoidStateType.Jumping) end) end
    end
  end)
  conn(UIS.InputBegan,function(i,gpe)
    if i.UserInputType~=EIT.Keyboard then return end
    if i.KeyCode==KC.RightControl and not gpe then
      if ST.panel then ST.panel.Visible=not ST.panel.Visible end
    end
  end)

  --// LOGO
  local function tryLogo()
    local path="hb2_logo.png"
    pcall(function()
      local data=game:HttpGet(LOGO)
      if writefile and type(data)=="string" and #data>1000 then writefile(path,data) end
    end)
    local cands={path}
    pcall(function() if getworkspacefolder then local f=getworkspacefolder() if f then table.insert(cands,f..path) end end end)
    for _,p in ipairs(cands) do
      pcall(function()
        if getcustomasset then
          local a=getcustomasset(p)
          if a and a~="" then
            if ST.logo then ST.logo.Image=a end
            if ST.infoLogo then ST.infoLogo.Image=a end
          end
        end
      end)
    end
  end
  task.spawn(function() pcall(tryLogo) end)

  --// CLEANUP
  local function cleanup()
    Store.LNHUB_RUNNING=false
    pcall(saveCfg)
    for _,c in ipairs(ST.cons) do pcall(function() c:Disconnect() end) end
    ST.cons={}
    for _,e in pairs(ST.esp) do
      pcall(function() if e.bg then e.bg:Destroy() end end)
      pcall(function() if e.hl then e.hl:Destroy() end end)
    end
    ST.esp={}
    if ST.speedConn then pcall(function() ST.speedConn:Disconnect() end) ST.speedConn=nil end
    if ST.flyObj then pcall(function() ST.flyObj:Destroy() end) ST.flyObj=nil end
    local me=hrp()
    if me then pcall(function() local a=me:FindFirstChild("LNHUB_FlyAtt") if a then a:Destroy() end end) end
    local h=hum()
    if h then
      h.PlatformStand=false
      if CFG.SpeedOn then h.WalkSpeed=ST.baseSpeed or 16 end
      if CFG.JumpOn then h.JumpPower=ST.baseJump or 50 end
      pcall(function() h:ChangeState(Enum.HumanoidStateType.GettingUp) end)
    end
    pcall(function() if ST.hudFrame then ST.hudFrame:Destroy() end end)
    pcall(function() if ST.circle then ST.circle:Destroy() end end)
    pcall(function() if ST.hud then ST.hud:Destroy() end end)
    pcall(function() if gui then gui:Destroy() end end)
    pcall(fpsBoost,false)
  end
  Store.LNHUB_STOP=cleanup

  --// INICIO
  pcall(function() panel.Size=U2(0,330*(tonumber(CFG.MenuSize) or 1),1,-20) end)
  pcall(function() ST.hud.BackgroundTransparency=CFG.HudAlpha end)
  pcall(show,"Aimbot")
  pcall(refreshSlot)
  if CFG.FpsBoost then pcall(fpsBoost,true) end
  task.delay(.6,function()
    notify("Ln HUB",T("Script carregado. RightControl esconde/mostra a janela.","Script loaded. RightControl hides/shows the window."),5)
  end)
end



