# msw_examples

  1. 디폴트 플레이어 (Global/DefaultPlayer.model)                                                                                                                                                                                                                                                                       
  UseCustomEquipOnly = true로 강제 커스텀 장비만 적용되며, 다음 6개 슬롯이 미리 채워져 있습니다.                                                            
                                                                                                                                                              ┌────────────────────────────────────────┬───────────────────────┬──────────────────────────────────┐                                                       │                  슬롯                  │        아이템         │               RUID               │                                                       ├────────────────────────────────────────┼───────────────────────┼──────────────────────────────────┤                                                     
  │ 헤어 (CustomHairEquip)                 │ 검은색 안개 설아 헤어 │ 13c4b092d693437cb51325ea2908d8d9 │
  ├────────────────────────────────────────┼───────────────────────┼──────────────────────────────────┤
  │ 모자 (CustomCapEquip)                  │ 낙원의 장미           │ 3a307ab1f0794a93b82bf394561c714c │
  ├────────────────────────────────────────┼───────────────────────┼──────────────────────────────────┤
  │ 망토 / 롱코트 (CustomLongcoatEquip)    │ 염원의 끝             │ dff0a6eaaaa34105bcaaa0f05377dbcd │
  ├────────────────────────────────────────┼───────────────────────┼──────────────────────────────────┤
  │ 신발 (CustomShoesEquip)                │ 이른 하교             │ 8250b406e6de42949b5a84dcc20dc847 │
  ├────────────────────────────────────────┼───────────────────────┼──────────────────────────────────┤
  │ 한손 무기 (CustomOneHandedWeaponEquip) │ 피의 서약             │ f30d9234d2084049803d386ced1ac9e1 │
  ├────────────────────────────────────────┼───────────────────────┼──────────────────────────────────┤
  │ 얼굴 장식 (CustomFaceAccessoryEquip)   │ 빛바랜 기억           │ 6aebc5e3b72c48148ef0197d0eb9b60d │
  └────────────────────────────────────────┴───────────────────────┴──────────────────────────────────┘

  부가 설정: maxHp = 1000, damageSkinId = 6ba67548f43f48f29eb23dafd0766383, script.PlayerHit(1초 immune cooldown) 및 script.PlayerAttack(데미지 50, 크리 30%
   / x2) 컴포넌트 부착.

  2. 좀비 머쉬맘 모델 (RootDesk/MyDesk/Models/Monsters/ZombieMushmom.model)

  - BaseModelId: null, Id: "zombiemushmom" — 직접 작성한 커스텀 몬스터 모델.
  - 컴포넌트 11종: TransformComponent, StateAnimationComponent, SpriteRendererComponent, RigidbodyComponent, MovementComponent, AIChaseComponent,
  StateComponent, HitComponent, DamageSkinSpawnerComponent, script.Monster, script.MonsterAttack.
  - ActionSheet 키는 모두 소문자 (stand / move / jump / attack / hit / die)로 좀비 머쉬맘 애니메이션 RUID에 매핑.
  - SortingLayer = "MapLayer0", OrderInLayer = 2, 기본 SpriteRUID a55d73ba7eb34794ac87ad5a961f5f92 (stand 클립).
  - 이동/점프: InputSpeed = 1.5, JumpForce = 6.0, AIChaseComponent.IsLegacy = false.
  - 충돌: HitComponent.BoxSize = (0.67, 1.42), ColliderOffset = (-0.005, 0.71), CollisionGroup.Id = 8992acd1e8cd45838db6f10a7b41df09, IsLegacy = false.     

  3. map01에 인스턴스 엔티티 5마리 배치

  map01.map은 MapComponent.TileMapMode = 0 (MapleTile) 사이드뷰 맵으로, IsInstanceMap = false인 일반 진입 맵입니다. ZombieMushmom_1 ~ ZombieMushmom_5 5개의 
  인스턴스가 modelId: "zombiemushmom" + origin.entry_id: "zombiemushmom"로 배치되며, 각 인스턴스는 TransformComponent.Position만 오버라이드합니다.

  ┌─────────────────────────────┬──────┬─────┐
  │            Path             │  x   │  y  │
  ├─────────────────────────────┼──────┼─────┤
  │ /maps/map01/ZombieMushmom_1 │ -7.0 │ 0.4 │
  ├─────────────────────────────┼──────┼─────┤
  │ /maps/map01/ZombieMushmom_2 │ -3.5 │ 0.4 │
  ├─────────────────────────────┼──────┼─────┤
  │ /maps/map01/ZombieMushmom_3 │  0.0 │ 0.4 │
  ├─────────────────────────────┼──────┼─────┤
  │ /maps/map01/ZombieMushmom_4 │  3.5 │ 0.4 │
  ├─────────────────────────────┼──────┼─────┤
  │ /maps/map01/ZombieMushmom_5 │  7.0 │ 0.4 │
  └─────────────────────────────┴──────┴─────┘

  SpawnLocation 엔티티(/maps/map01/SpawnLocation)도 함께 배치되어 진입 지점 역할을 합니다.

  4. StageClearLogic (RootDesk/MyDesk/StageManager/StageClearLogic.mlua)

  @Logic ServerOnly 싱글톤. map01의 클리어 판정과 인스턴스 룸 이송을 담당.

  - 프로퍼티: SourceMapName = "map01", TargetMapName = "InGame", InstanceKey = "stage_ingame", TotalZombies = 5(@Sync), DeadCount = 0(@Sync), PollInterval =
   0.5.
  - OnBeginPlay에서 _TimerService:SetTimerRepeat(self.PollMonsters, 0.5)로 0.5초마다 PollMonsters 실행.
  - PollMonsters:
    a. /maps/map01/ZombieMushmom_i 경로(i=1..5)로 _EntityService:GetEntityByPath를 돌려 살아있는 좀비 수 집계.
    b. 첫 번째 단계: 5마리가 모두 보이기 전까지는 (seenAllAlive = false) 카운팅을 잠시 보류 — 맵 진입 직후 엔티티가 아직 인스턴스화되지 않아 0으로 잘못     
  잡히는 케이스 방어.
    c. 두 번째 단계: 모두 살아있는 상태를 한 번이라도 본 뒤부터 DeadCount = TotalZombies - aliveCount로 갱신하고, aliveCount == 0이 되는 순간 cleared =     
  true로 잠근 뒤 MoveAllToInGame() 호출.
  - MoveAllToInGame:
    - _UserService:GetUsersByMapName("map01")로 map01에 있는 모든 유저 엔티티 수집 → 각 PlayerComponent.UserId 추출.
    - _RoomService:GetOrCreateInstanceRoom("stage_ingame", 10)으로 정원 10명짜리 인스턴스 룸 보장.
    - _RoomService:MoveUsersToInstanceRoom("stage_ingame", userIds, "InGame")으로 일괄 이송.

  5. HudUpdater (RootDesk/MyDesk/HudUpdater.mlua)

  @Logic ClientOnly 싱글톤. 화면 좌상단 HUD 텍스트를 0.2초 주기로 갱신.

  - 바인딩(타입 TextComponent, UUID 직접 지정 — 드래그 없이 코드에서 결합):
    - hpText = "a4f1c1d2-1a2b-4c3d-9e4f-501020304051" → /ui/DefaultGroup/HudHpText
    - killText = "a4f1c1d2-1a2b-4c3d-9e4f-501020304052" → /ui/DefaultGroup/HudKillText
  - 갱신 내용:
    - _UserService.LocalPlayer.PlayerComponent.Hp / MaxHp로 "HP: %d / %d" 표시.
    - _StageClearLogic.DeadCount / TotalZombies로 "잡은 좀비: %d / %d" 표시.
  - HUD 텍스트는 DefaultGroup.ui에 정의되어 있고, 외곽선·드롭섀도우가 켜진 굵은 36/32pt 글꼴(SortingLayer "UI", OrderInLayer 100).

  6. InGame 인스턴스 맵 (map/InGame.map)

  - MapComponent.IsInstanceMap = true, TileMapMode = 0 (MapleTile 사이드뷰).
  - 좌→우 직선 평지 풋홀드(y ≈ -2.36) 17개 + 양쪽 끝 수직 가드. 좀비 처치 후 도착하는 클리어 보상 공간.
  - 배경(BackgroundComponent, RUID 794ad8421e2543d8a6d2c70307637450), TileMap, MapleMapLayer 정상 구성.
  - StageClearLogic.InstanceKey = "stage_ingame"로 룸 인스턴스가 매칭되며, RoomService:GetOrCreateInstanceRoom으로 정원 10명 룸이 동적으로 생성됨.

  7. map01 → InGame 이송 로직

  서버 흐름:

  1. 플레이어가 map01 진입.
  2. StageClearLogic이 매 0.5초 polling, 처음 5마리 모두 인식한 뒤부터 사망 카운트 증가.
  3. 5마리 모두 처치되면 cleared = true로 잠금 후 MoveAllToInGame 1회 실행:
    - 인스턴스 룸 stage_ingame 보장 → MoveUsersToInstanceRoom으로 map01에 있던 모든 유저를 InGame 맵으로 동시 이송.
  4. HUD의 잡은 좀비: 5 / 5가 클리어 직전 표시되고, 이송 후 InGame에서는 좀비가 없으므로 동일 카운터는 더 이상 증가하지 않음.

  8. 플레이어가 몬스터 처치 시 아이템 드랍

  - 데미지 흐름: PlayerAttack(서버, AttackComponent 상속)이 BoxShape로 CollisionGroups.Monster를 공격 → Monster.HandleHitEvent(HitEvent)가 발생 → Hp -=     
  TotalDamage → 0 이하가 되면 Monster:Dead() 호출.
  - Monster:Dead()는 사망 동작이 시작되는 바로 그 시점에 다음을 수행:
    a. IsDead = true 마킹.
    b. 드랍 스폰 — Monster:SpawnDropItem() 호출.
        - 본체 중심 위치 = WorldPosition + (0, 0.7, 0) 으로 보정.
      - _SpawnService:SpawnByModelId("dropitem", "DropItem_<Entity.Id>", dropPos, self.Entity.CurrentMap)로 새 엔티티 생성. parent는 반드시 현재 맵.        
    c. AI / Movement / Hit / MonsterAttack 컴포넌트 비활성화.
    d. StateComponent:ChangeState("DEAD")로 사망 애니메이션 재생.
    e. GetDieAnimationLength()로 DEAD 클립의 실제 재생 시간 측정 → max(dieLength, DestroyDelay=0.6)만큼 후 엔티티 숨김 후 Destroy().
  - 드랍 모델 RootDesk/MyDesk/Models/Items/DropItem.model (Id: "dropitem"):
    - 컴포넌트: TransformComponent, SpriteRendererComponent, script.DropItem.
    - SpriteRUID = 6e6f5d3e8e5c48a094ade2d31103eeca (32×32 sprite-8919598), OrderInLayer = 5, SortingLayer = "MapLayer0".
    - script.DropItem 기본값: PickupRange = 1.5, ArcHeight = 0.7, ArcDuration = 0.5, PickupDuration = 0.5.
  - 드랍 연출 — script.DropItem 서버 OnUpdate:
    - 스폰 직후 ArcDuration(0.5s) 동안 y = startY + sin(p·π) · ArcHeight(0.7) 사인 곡선으로 위로 솟았다가 원위치로 착지.
    - Position이 @Sync이므로 모든 클라이언트에 동일하게 보임.

  9. 플레이어가 Z 키로 획득

  - 클라이언트 OnUpdate:
    - 매 프레임 로컬 플레이어와 드랍의 거리 계산 (몸 중심 보정 +0.5y). dist <= PickupRange(1.5)이면 in-range.
    - 외곽선 강조: in-range일 때 SpriteRendererComponent.Color를 노란빛으로 틴트하고 sin(t·8) 펄스(0.85~1.0)로 깜빡이게 만들어 "획득 가능" 신호를 명확히    
  표시. 범위를 벗어나면 화이트로 복귀. (서버는 평상시 Color를 건드리지 않으므로 클라 로컬 오버라이드가 유지됨.)
    - Z 키 엣지 디텍션: _InputService:IsKeyPressed(KeyboardKey.Z)가 false → true로 전환되는 프레임 + in-range + 미획득 상태일 때
  self:RequestPickup(_UserService.LocalPlayer)를 호출. WasZPressed로 홀드 시 반복 트리거 차단.
  - 서버 RequestPickup(Entity player) (@ExecSpace("Server")):
    - 이미 IsPicked이면 무시.
    - 거리 재검증 (PickupRange + 0.5만큼 슬랙). 통과 시:
        - IsPicked = true (@Sync), PickerEntity 저장, PickStartPos = 현재 Position, PickStartTime = ElapsedSeconds.
      - 로그: DropItem picked up by <UserId>.
  - 획득 트윈 (서버 OnUpdate, IsPicked == true):
    - PickupDuration(0.5s) 동안 Position을 PickStartPos에서 플레이어의 몸 중심(Picker.WorldPosition + (0, 0.5, 0))으로 선형 보간 → 클라이언트는 동기화된    
  위치로 자연스럽게 빨려 들어가는 모습을 봄.
    - 같은 트윈 동안 SpriteRendererComponent.Color = (1, 1, 1, 1 - p)로 알파를 1 → 0까지 페이드.
    - p >= 1이 되는 순간 self.Entity:Destroy()로 엔티티 제거.
  - 클라이언트는 IsPicked == true가 되는 즉시 외곽선/Z 핸들링을 종료하고 서버가 만드는 위치·알파 동기화만 그대로 렌더 → 모든 클라이언트가 동일한 "획득 흡수 
  + 페이드 아웃" 연출을 봄.

  ---
  추가로 만들어진 파일 / 수정된 파일은 다음과 같습니다.

  - 신규: RootDesk/MyDesk/Models/Items.directory, RootDesk/MyDesk/Models/Items/DropItem.model, RootDesk/MyDesk/DropItem.mlua
  - 수정: RootDesk/MyDesk/Monster.mlua (Dead() 시작부에서 SpawnDropItem() 호출 추가)
