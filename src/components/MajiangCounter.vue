<template>
  <div class="majiang-counter">
    <h1>麻将计分器</h1>
    
    <!-- 选手信息区域 -->
    <div class="players-section">
      <div class="player-column" v-for="(player, index) in players" :key="index">
        <h3>选手 {{ index + 1 }}</h3>
        
        <!-- 庄家选择 -->
        <div class="dealer-selection">
          <label>
            <input 
              type="radio" 
              :value="index" 
              v-model="dealerIndex"
              name="dealer"
            />
            庄家
          </label>
        </div>
        
        <!-- 选手姓名 -->
        <div class="input-group">
          <label>姓名:</label>
          <input 
            type="text" 
            v-model="player.name" 
            :placeholder="`选手${index + 1}`"
          />
        </div>
        
         <!-- 开始前总分 -->
         <div class="input-group">
           <label>开始前总分:</label>
           <input 
             type="number" 
             v-model.number="player.initialScore" 
             placeholder="0"
           />
         </div>
        
        <!-- 当前分数 -->
        <div class="input-group">
          <label>当前分数:</label>
          <input 
            type="number" 
            v-model.number="player.currentScore" 
            placeholder="25000"
          />
        </div>
      </div>
    </div>
    
    <!-- 游戏设置区域 -->
    <div class="game-settings">
      <div class="settings-row">
        <div class="input-group">
          <label>本局晋升条件:</label>
          <select v-model.number="promotionCondition">
            <option value="1">1</option>
            <option value="2">2</option>
            <option value="3">3</option>
          </select>
        </div>

        <div class="input-group">
          <label>切上满贯:</label>
          <input 
            type="checkbox" 
            v-model="cutManganFlag" 
          />
        </div>
        
        <div class="input-group">
          <label>供托数:</label>
          <input 
            type="number" 
            v-model.number="kyotaku" 
            placeholder="0"
            min="0"
          />
        </div>
        
        <div class="input-group">
          <label>本场数:</label>
          <input 
            type="number" 
            v-model.number="honba" 
            placeholder="0"
            min="0"
          />
        </div>
        <div class="input-group">
            pt变化：
            <div class="input-group">
                一位：
                <input 
                    type="number" 
                    v-model.number="ptChange[0]" 
                    placeholder="0"
                    min="0"
                />
            </div>
            <div class="input-group">
                二位：
                <input 
                    type="number" 
                    v-model.number="ptChange[1]" 
                    placeholder="0"
                    min="0"
                />
            </div>
            <div class="input-group">
                三位：
                <input 
                    type="number" 
                    v-model.number="ptChange[2]" 
                    placeholder="0"
                    min="0"
                />
            </div>
            <div class="input-group">
                四位：
                <input 
                    type="number" 
                    v-model.number="ptChange[3]" 
                    placeholder="0"
                    min="0"
                />
            </div>
        </div>
      </div>
      <div class="button-container">
      <button @click="calculate" class="calculate-btn">计算</button>
      <button @click="reset" class="calculate-btn">重置</button>
      </div>
    </div>
    
    <!-- 结果输出区域 -->
    <div class="results-section">
      <h3>晋级条件计算结果</h3>
      
      <!-- 五个并列竖框 -->
      <div class="results-grid-vertical">
        <!-- 四个选手的晋级条件 -->
        <div class="result-box-vertical" v-for="(result, index) in playerResults" :key="index">
          <h4>{{ players[index].name || `选手${index + 1}` }}</h4>
          <div class="result-content-vertical">{{ result }}</div>
        </div>
        
        <!-- 未胡牌听牌的晋级条件 -->
        <div class="result-box-vertical tenpai-result">
          <h4>未胡牌听牌晋级条件</h4>
          <div class="result-content-vertical">{{ tenpaiResult }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'
import scoreTableData from '../data/majiangScoreTable.json'
import scoreTableDataKili from '../data/majiangScoreTableKili.json'

// 选手数据结构
interface Player {
  name: string
  initialScore: number
  currentScore: number
  totalScore: number
}

// 初始化选手数据
// const players = reactive<Player[]>([
//   { name: '', initialScore: 0, currentScore: 25000, totalScore: 0 },
//   { name: '', initialScore: 0, currentScore: 25000, totalScore: 0 },
//   { name: '', initialScore: 0, currentScore: 25000, totalScore: 0 },
//   { name: '', initialScore: 0, currentScore: 25000, totalScore: 0 }
// ])
//测试用数据
const players = reactive<Player[]>([
  { name: '盛逸来', initialScore: -14.4, currentScore: 79400, totalScore: 0 },
  { name: '朱嘉鹏', initialScore: 14.9, currentScore: 13000, totalScore: 0 },
  { name: '吴炜东', initialScore: -65.6, currentScore: 21900, totalScore: 0 },
  { name: '陈泽强', initialScore: 65.1, currentScore: -14300, totalScore: 0 }
])

// 游戏设置
const dealerIndex = ref<number>(0) // 庄家索引
const promotionCondition = ref<number>(1) // 晋升条件
const kyotaku = ref<number>(0) // 供托数
const honba = ref<number>(0) // 本场数
const cutManganFlag = ref<boolean>(false) // 切上满贯标志
const ptChange = ref<number[]>([50, 10, -10, -30]) // pt变化

// 计算结果
const playerResults = ref<string[]>(['', '', '', ''])
const tenpaiResult = ref<string>('')

// 获取胡牌分数的函数
const getWinScore = (isDealer: boolean, han: string, fu: string): { ron: number, tsumo: any , type: string} => {
  const kyotakuBonus = kyotaku.value * 1000
  const honbaBonus = honba.value * 300
  
  try {
    const scoreTable = cutManganFlag.value ? scoreTableDataKili : scoreTableData
    const hanKey = han
    const fuKey = fu
    
    if (isDealer) {
      const scoreData = (scoreTable.dealerScoreTable.scoreData as any)[hanKey]
      if (scoreData && typeof scoreData === 'object') {
        const fuData = scoreData[fuKey]
        if (fuData && typeof fuData === 'object') {
          const ronScore = typeof fuData.ron === 'number' ? fuData.ron + kyotakuBonus + honbaBonus : 0
          const tsumoScore = typeof fuData.tsumo === 'number' ? fuData.tsumo : 0
          return { ron: ronScore, tsumo: tsumoScore, type: fuData.type }
        }
      }
    } else {
      const scoreData = (scoreTable.playerScoreTable.scoreData as any)[hanKey]
      if (scoreData && typeof scoreData === 'object') {
        const fuData = scoreData[fuKey]
        if (fuData && typeof fuData === 'object') {
          const ronScore = typeof fuData.ron === 'number' ? fuData.ron + kyotakuBonus + honbaBonus : 0
          const tsumoData = fuData.tsumo
          return { ron: ronScore, tsumo: tsumoData, type: fuData.type }
        }
      }
    }
  } catch (error) {
    console.error('获取胡牌分数失败:', error)
  }
  
  // 没有这种组合，返回跳过校验
  return { ron: null as any | number, tsumo: null as any | number, type: null as any | string }
}

// 计算自摸后的分数变化
const calculateTsumoResult = (playerIndex: number, isDealer: boolean, tsumoScore: any, currentScores: number[]) => {
  const newScores = [...currentScores]
  
  if (isDealer) {
    // 庄家自摸：每家付给庄家
    const eachPay = typeof tsumoScore === 'number' ? tsumoScore : 0
    for (let i = 0; i < 4; i++) {
      if (i === playerIndex) {
        newScores[i] += eachPay * 3 + kyotaku.value * 1000 + honba.value * 300
      } else {
        newScores[i] -= eachPay + honba.value * 100
      }
    }
  } else {
    // 闲家自摸：庄家付大头，其他闲家付小头
    if (tsumoScore && typeof tsumoScore === 'object') {
      const dealerPay = tsumoScore.dealer || 0
      const playerPay = tsumoScore.player || 0
      
      for (let i = 0; i < 4; i++) {
        if (i === playerIndex) {
          newScores[i] += dealerPay + playerPay * 2 + kyotaku.value * 1000 + honba.value * 300
        } else if (i === dealerIndex.value) {
          newScores[i] -= dealerPay + honba.value * 100
        } else {
          newScores[i] -= playerPay + honba.value * 100
        }
      }
    }
  }
  //分数变化后根据currentScore顺位获取pt计算新的总分
  const playersWithIndex = []
  for (let i = 0; i < 4; i++) {
    const player = players[i]
    const playerScore = newScores[i]
    playersWithIndex.push({
      player,
      originalIndex: i,
      currentScore: playerScore
    })
  }
  playersWithIndex.sort((a, b) => b.currentScore - a.currentScore)
  for (let i = 0; i < 4; i++) {
    newScores[playersWithIndex[i].originalIndex] += ptChange.value[playersWithIndex.indexOf(playersWithIndex[i])]*1000
  }
  return newScores
}

// 计算直击后的分数变化
const calculateRonResult = (winnerIndex: number, loserIndex: number, ronScore: number, currentScores: number[]) => {
  const newScores = [...currentScores]
  newScores[winnerIndex] += ronScore
  newScores[loserIndex] -= ronScore
  //分数变化后根据currentScore顺位获取pt计算新的总分
  const playersWithIndex = []
  for (let i = 0; i < 4; i++) {
    const player = players[i]
    const playerScore = newScores[i]
    playersWithIndex.push({
      player,
      originalIndex: i,
      currentScore: playerScore
    })
  }
  playersWithIndex.sort((a, b) => b.currentScore - a.currentScore)
  for (let i = 0; i < 4; i++) {
    newScores[playersWithIndex[i].originalIndex] += ptChange.value[playersWithIndex.indexOf(playersWithIndex[i])]*1000
  }
  return newScores
}
//寻找听牌时所有可能的晋级条件
const findMinTenpaiConditions = (players: Player[], promotionCondition: number) => {
  const currentScores = players.map(p => p.currentScore)
  let resultText = ''
  
  // 计算当前排名
  const getCurrentRanking = (scores: number[]) => {
    const totalScores = scores.map((score, i) => score + Math.round(players[i].initialScore * 1000))
    const playersWithIndex = totalScores.map((totalScore, index) => ({ 
      index, 
      totalScore, 
      name: players[index].name || `选手${index + 1}`
    }))
    playersWithIndex.sort((a, b) => b.totalScore - a.totalScore)
    return playersWithIndex
  }
  
  // 应用PT变化
  const applyPtChange = (scores: number[]) => {
    const newScores = [...scores]
    const playersWithIndex = newScores.map((totalScore, index) => ({ index, totalScore }))
    playersWithIndex.sort((a, b) => b.totalScore - a.totalScore)
    
    for (let i = 0; i < 4; i++) {
      const playerIndex = playersWithIndex[i].index
      newScores[playerIndex] += ptChange.value[i] * 1000
    }
    return newScores
  }
  
  // 计算听牌分数变化
  const calculateTenpaiScores = (tenpaiPlayers: number[], bonus: number) => {
    const newScores = [...currentScores]
    const nonTenpaiCount = 4 - tenpaiPlayers.length
    
    if (nonTenpaiCount > 0) {
      const payPerPlayer = (bonus * tenpaiPlayers.length) / nonTenpaiCount
      
      for (let i = 0; i < 4; i++) {
        if (tenpaiPlayers.includes(i)) {
          newScores[i] += bonus
        } else {
          newScores[i] -= payPerPlayer
        }
      }
    }
    
    return applyPtChange(newScores)
  }
  
  // 获取晋级人员
  const getPromotedPlayers = (scores: number[]) => {
    const ranking = getCurrentRanking(scores)
    return ranking.slice(0, promotionCondition).map(p => p.name)
  }
  
  // 1. 四人听牌或无人听牌 - 只有PT变化
  const noTenpaiScores = applyPtChange(currentScores)
  const noTenpaiPromoted = getPromotedPlayers(noTenpaiScores)
  resultText += `【四人听牌/无人听牌】\n`
  resultText += `晋级人员: ${noTenpaiPromoted.join(', ')}\n\n`
  
  // 2. 一人听牌，其他三人未听牌 - 听牌者+3000分
  resultText += `【一人听牌情况】\n`
  for (let i = 0; i < 4; i++) {
    const tenpaiScores = calculateTenpaiScores([i], 3000)
    const tenpaiPromoted = getPromotedPlayers(tenpaiScores)
    const playerName = players[i].name || `选手${i + 1}`
    resultText += `${playerName}听牌: ${tenpaiPromoted.join(', ')}\n`
  }
  resultText += '\n'
  
  // 3. 两人听牌，两人未听牌 - 听牌者各+1500分
  resultText += `【两人听牌情况】\n`
  for (let i = 0; i < 4; i++) {
    for (let j = i + 1; j < 4; j++) {
      const tenpaiScores = calculateTenpaiScores([i, j], 1500)
      const tenpaiPromoted = getPromotedPlayers(tenpaiScores)
      const player1Name = players[i].name || `选手${i + 1}`
      const player2Name = players[j].name || `选手${j + 1}`
      resultText += `${player1Name}+${player2Name}听牌: ${tenpaiPromoted.join(', ')}\n`
    }
  }
  resultText += '\n'
  
  // 4. 三人听牌，一人未听牌 - 听牌者各+1000分
  resultText += `【三人听牌情况】\n`
  for (let i = 0; i < 4; i++) {
    const tenpaiPlayers = [0, 1, 2, 3].filter(idx => idx !== i)
    const tenpaiScores = calculateTenpaiScores(tenpaiPlayers, 1000)
    const tenpaiPromoted = getPromotedPlayers(tenpaiScores)
    const nonTenpaiName = players[i].name || `选手${i + 1}`
    const tenpaiNames = tenpaiPlayers.map(idx => players[idx].name || `选手${idx + 1}`)
    resultText += `${tenpaiNames.join('+')}听牌(${nonTenpaiName}未听): ${tenpaiPromoted.join(', ')}\n`
  }
  
  return resultText
}

// 应用PT变化的函数
const applyPtChangeToScores = (scores: number[]) => {
  const newScores = [...scores]
  const playersWithIndex = newScores.map((score, index) => ({ index, score }))
  playersWithIndex.sort((a, b) => b.score - a.score)
  
  for (let i = 0; i < 4; i++) {
    const playerIndex = playersWithIndex[i].index
    newScores[playerIndex] += ptChange.value[i] * 1000
  }
  return newScores
}

// 寻找最低晋级条件
const findMinWinConditions = (playerIndex: number, targetScore: number, currentScores: number[], isDealer: boolean) => {
  const results = {
    tsumo: null as any,
    ronCompetitor: new Map<number, any>() as Map<number, any>
  }
  
  // 遍历不同番符组合
  const hanOptions = ['1番', '2番', '3番', '4番', '5番', '6番', '7番', '8番', '9番', '10番', '11番', '12番', '13番', '双倍役满', '三倍役满']
  const fuOptions = ['20符', '25符', '30符', '40符', '50符', '60符']

  for (const han of hanOptions) {
    for (const fu of fuOptions) {
      const winScore = getWinScore(isDealer, han, fu)
      
      // 检查自摸
      if (!results.tsumo && winScore.tsumo) {
        const newScores = calculateTsumoResult(playerIndex, isDealer, winScore.tsumo, currentScores)
        const newTotalScores = newScores.map((score, i) => score + Math.round(players[i].initialScore * 1000))
        const sortedScores = [...newTotalScores].sort((a, b) => b - a)
        const newRank = sortedScores.indexOf(newTotalScores[playerIndex]) + 1
        
        if (newRank <= promotionCondition.value) {
          results.tsumo = { han, fu, score: winScore.tsumo, newRank, type: winScore.type }
        }
      }
      
      // 检查直击胡牌（合并竞争家和非竞争家的检查）
      if ((!results.ronCompetitor.get(playerIndex)) && winScore.ron > 0) {
        // 获取当前排名情况（考虑PT变化）
        const currentScoresWithPt = applyPtChangeToScores(currentScores)
        const playersWithIndex = currentScoresWithPt.map((score, index) => ({ 
          originalIndex: index,
          totalScore: score + Math.round(players[index].initialScore * 1000)
        }))
        playersWithIndex.sort((a, b) => b.totalScore - a.totalScore)


        
        for (let targetIndex = 0; targetIndex < 4; targetIndex++) {
          if (targetIndex === playerIndex) continue
          if (results.ronCompetitor.get(playerIndex)) continue
          
          const newScores = calculateRonResult(playerIndex, targetIndex, winScore.ron, currentScores)
          const newTotalScores = newScores.map((score, i) => score + Math.round(players[i].initialScore * 1000))
          const sortedScores = [...newTotalScores].sort((a, b) => b - a)
          const newRank = sortedScores.indexOf(newTotalScores[playerIndex]) + 1
          
          if (newRank <= promotionCondition.value) {
            // 判断是竞争家还是非竞争家
            if (!results.ronCompetitor.get(targetIndex)) {
              results.ronCompetitor.set(targetIndex, { han, fu, score: winScore.ron, target: targetIndex, newRank, type: winScore.type })
            }
          }
        }
      }
      
      // 如果都找到了，提前退出
      if (results.tsumo && results.ronCompetitor.size === 3) {
        break
      }
    }
    if (results.tsumo && results.ronCompetitor.size === 3) {
      break
    }
  }
  
  return results
}

// 寻找最高失分晋级条件
const findMaxWinConditions = (playerIndex: number, currentScores: number[]) => {
  const results = {
    fallMaxRon: new Map<number, any>() as Map<number, any>,
    fallMaxRonTemp: new Map<number, any>() as Map<number, any>,
    fallMaxTsumo: new Map<number, any>() as Map<number, any>,
    fallMaxTsumoTemp: new Map<number, any>() as Map<number, any>,
    fallMinTsumo: new Map<number, any>() as Map<number, any>
  }
  
  // 遍历不同番符组合
  const hanOptions = ['1番', '2番', '3番', '4番', '5番', '6番', '7番', '8番', '9番', '10番', '11番', '12番', '13番', '双倍役满', '三倍役满']
  const fuOptions = ['20符', '25符', '30符', '40符', '50符', '60符']
  
  let zimoFlag = [0,0,0,0];
  let ronFlag = [0,0,0,0];
  for (const han of hanOptions) {
    for (const fu of fuOptions) {
      
      //检查最大放铳其他人后仍然能晋级的情况

        for (let targetIndex = 0; targetIndex < 4; targetIndex++) {
          if (targetIndex === playerIndex) continue

          
          const targetIsDealer = targetIndex === dealerIndex.value
            const winScore = getWinScore(targetIsDealer, han, fu)
            if(winScore.ron && winScore.ron > 0){
            const newScores = calculateRonResult(targetIndex, playerIndex, winScore.ron, currentScores)
            const newTotalScores = newScores.map((score, i) => score + Math.round(players[i].initialScore * 1000))
            const sortedScores = [...newTotalScores].sort((a, b) => b - a)
            const newRank = sortedScores.indexOf(newTotalScores[playerIndex]) + 1
            if (newRank <= promotionCondition.value) {
              results.fallMaxRonTemp.set(targetIndex, { han, fu, score: winScore.ron, target: targetIndex, newRank, type: winScore.type })
              ronFlag[targetIndex] = 1;
            
            }else{
              if(ronFlag[targetIndex] === 1){
                results.fallMaxRon.set(targetIndex, results.fallMaxRonTemp.get(targetIndex));
                ronFlag[targetIndex] = 2;
              }
            }
        }
        if(winScore.tsumo && (typeof winScore.tsumo === 'object' || typeof winScore.tsumo === 'number')){
          const zimonewScores = calculateTsumoResult(targetIndex, targetIsDealer, winScore.tsumo, currentScores)
        const zimonewTotalScores = zimonewScores.map((score, i) => score + Math.round(players[i].initialScore * 1000))
        const zimosortedScores = [...zimonewTotalScores].sort((a, b) => b - a)
        const zimonewRank = zimosortedScores.indexOf(zimonewTotalScores[playerIndex]) + 1
        if (zimonewRank <= promotionCondition.value) {
            if(!results.fallMinTsumo.get(targetIndex)){
              results.fallMinTsumo.set(targetIndex, { han, fu, score: winScore.tsumo, zimonewRank, type: winScore.type })
            } 
                results.fallMaxTsumoTemp.set(targetIndex, { han, fu, score: winScore.tsumo, zimonewRank, type: winScore.type })
                zimoFlag[targetIndex] = 1;
            
          }else{
            if(zimoFlag[targetIndex] === 1){
                results.fallMaxTsumo.set(targetIndex, results.fallMaxTsumoTemp.get(targetIndex));
                zimoFlag[targetIndex] = 2;
            }
          }
        }
        
    }

    }
  }
  
  return results
}

const reset = () => {

  players.forEach((player, idx) => {
    player.name = '';
    player.initialScore = 0;
    player.currentScore = 25000;
    player.totalScore = 0;
  })
}

// 计算晋级条件的函数
const calculate = () => {
  try {
    const promotionRank = promotionCondition.value
    
    // 计算所有选手当前总分：当前分数 + 开始前总分 × 1000
    players.forEach(player => {
      player.totalScore = player.currentScore + Math.round(player.initialScore * 1000)
    })
    
    // 创建带索引的选手数组并按总分排序
    const playersWithIndex = players.map((player, index) => ({ player, originalIndex: index }))
    playersWithIndex.sort((a, b) => b.player.totalScore - a.player.totalScore)
    
    // 计算每个选手的晋级条件
    for (let i = 0; i < 4; i++) {
      const { player, originalIndex } = playersWithIndex[i]
      const isDealer = originalIndex === dealerIndex.value
      const currentRank = i + 1
      
        // 需要超越的选手
        const targetRank = promotionRank
        const targetPlayer = playersWithIndex[targetRank - 1]
        const scoreDiff = targetPlayer.player.totalScore - player.totalScore
        
        // 获取当前分数数组
        const currentScores = players.map(p => p.currentScore)
        
        // 寻找最低晋级条件
        const winConditions = findMinWinConditions(originalIndex, targetPlayer.player.totalScore, currentScores, isDealer)
        const maxWinConditions = findMaxWinConditions(originalIndex, currentScores)
        
        let resultText = `====晋级条件====\n\n`
        
        // 显示自摸条件
        if (winConditions.tsumo) {
          const tsumo = winConditions.tsumo
          resultText += `====自摸条件====\n`
          if (isDealer) {
            resultText += `自摸: ${tsumo.type ? `(${tsumo.type})` : `${tsumo.han}${tsumo.fu}` } (每家${tsumo.score}分)\n`
          } else {
            resultText += `自摸: ${tsumo.type ? `(${tsumo.type})` : `${tsumo.han}${tsumo.fu}` } (庄${tsumo.score.dealer}/闲${tsumo.score.player})\n`
          }
        }
        if (winConditions.ronCompetitor) {
          resultText += `====直击条件====\n`
        }
        
        // 显示直击竞争对手条件
        if (winConditions.ronCompetitor) {
          for(let i = 0; i < 4; i++){
            if(winConditions.ronCompetitor.get(i)){
            //   console.log(i, winConditions.ronCompetitor.get(i))
              const ron = winConditions.ronCompetitor.get(i)
              const targetName = players[ron.target].name || `选手${ron.target + 1}`
              resultText += `直击${targetName}: ${ron.type ? `(${ron.type})` : `${ron.han}${ron.fu}` }  (${ron.score}分)\n`
            }
          }
        }    

        if (maxWinConditions.fallMaxRon || maxWinConditions.fallMaxTsumo || maxWinConditions.fallMinTsumo) {
          resultText += `====电报条件====\n`
        }
        if (maxWinConditions.fallMaxRon) {
            for (const [targetIndex, fallMaxRon] of maxWinConditions.fallMaxRon.entries()) {
              const targetName = players[targetIndex].name || `选手${targetIndex + 1}`
              resultText += `最大放铳${targetName} : ${fallMaxRon.type ? `(${fallMaxRon.type})` : `${fallMaxRon.han}${fallMaxRon.fu}` } (${fallMaxRon.score}分)\n`
            }
        }
        
        if (maxWinConditions.fallMaxTsumo || maxWinConditions.fallMinTsumo) {
            for(let i = 0; i < 4; i++){
                const targetName = players[i].name || `选手${i + 1}`
                let isTargetDealer = i === dealerIndex.value
                // console.log(i, targetName)
                // console.log(maxWinConditions.fallMaxTsumo.get(i), maxWinConditions.fallMinTsumo.get(i))
                if(maxWinConditions.fallMaxTsumo.get(i) || maxWinConditions.fallMinTsumo.get(i)){
                    const fallMaxTsumo = maxWinConditions.fallMaxTsumo.get(i)
                    const fallMinTsumo = maxWinConditions.fallMinTsumo.get(i)
                    if(isTargetDealer){
                        resultText += `最大被${targetName}自摸: ${fallMinTsumo ? `${fallMinTsumo.type ? `(${fallMinTsumo.type})` : `${fallMinTsumo.han}${fallMinTsumo.fu}` } (${fallMinTsumo.score}分)以上` : ''} ${fallMaxTsumo ? `${fallMaxTsumo.type ? `(${fallMaxTsumo.type})` : `${fallMaxTsumo.han}${fallMaxTsumo.fu}` } (${fallMaxTsumo.score}分)以下` : ''} \n`
                    } else {
                        resultText += `最大被${targetName}自摸: ${fallMinTsumo ? `${fallMinTsumo.type ? `(${fallMinTsumo.type})` : `${fallMinTsumo.han}${fallMinTsumo.fu}` } (庄${fallMinTsumo.score.dealer}/闲${fallMinTsumo.score.player})以上` : ''} ${fallMaxTsumo ? `${fallMaxTsumo.type ? `(${fallMaxTsumo.type})` : `${fallMaxTsumo.han}${fallMaxTsumo.fu}` } (庄${fallMaxTsumo.score.dealer}/闲${fallMaxTsumo.score.player})以下` : ''} \n`
                    }
                }
            }
        }
        
        // resultText += `\n${isDealer ? '(庄家)' : '(闲家)'}`
        playerResults.value[originalIndex] = resultText
      }
    
    
    // 计算未胡牌听牌的晋级条件
    let tenpaiText = findMinTenpaiConditions(players, promotionCondition.value);
    
    tenpaiResult.value = tenpaiText
    
  } catch (error) {
    console.error('计算错误:', error)
    for (let i = 0; i < 4; i++) {
      playerResults.value[i] = '计算错误，请检查输入数据'
    }
    tenpaiResult.value = '计算错误，请检查输入数据'
  }
}
</script>

<style scoped>
.majiang-counter {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Microsoft YaHei', sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
}

.players-section {
  display: flex;
  gap: 20px;
  margin-bottom: 30px;
  justify-content: space-between;
}

.player-column {
  flex: 1;
  background: #f8f9fa;
  border: 2px solid #e9ecef;
  border-radius: 10px;
  padding: 20px;
  min-height: 300px;
}

.player-column h3 {
  text-align: center;
  color: #495057;
  margin-bottom: 15px;
  border-bottom: 2px solid #dee2e6;
  padding-bottom: 10px;
}

.dealer-selection {
  text-align: center;
  margin-bottom: 15px;
}

.dealer-selection label {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-weight: bold;
  color: #dc3545;
}

.dealer-selection input[type="radio"] {
  transform: scale(1.2);
}

.input-group {
  margin-bottom: 15px;
}

.input-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #495057;
}

.input-group input,
.input-group select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ced4da;
  border-radius: 5px;
  font-size: 14px;
  box-sizing: border-box;
}

.input-group input:focus,
.input-group select:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.game-settings {
  background: #ffffff;
  border: 2px solid #007bff;
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 30px;
}

.settings-row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
  align-items: end;
}

.settings-row .input-group {
  flex: 1;
  margin-bottom: 0;
}

.button-container {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.calculate-btn {
  width: 100%;
  padding: 12px 24px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s;
}

.calculate-btn:hover {
  background: #0056b3;
}

.calculate-btn:active {
  transform: translateY(1px);
}

.results-section {
  background: #f8f9fa;
  border-radius: 10px;
  padding: 20px;
}

.results-section h3 {
  text-align: center;
  color: #495057;
  margin-bottom: 20px;
}

.results-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
}

.results-grid-vertical {
  display: flex;
  gap: 15px;
  justify-content: space-between;
}

.result-box {
  background: white;
  border: 1px solid #dee2e6;
  border-radius: 8px;
  padding: 15px;
  min-height: 100px;
}

.result-box-vertical {
  background: white;
  border: 1px solid #dee2e6;
  border-radius: 8px;
  padding: 15px;
  min-height: 300px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.result-box h4 {
  margin: 0 0 10px 0;
  color: #495057;
  text-align: center;
  border-bottom: 1px solid #dee2e6;
  padding-bottom: 8px;
}

.result-box-vertical h4 {
  margin: 0 0 15px 0;
  color: #495057;
  text-align: center;
  border-bottom: 2px solid #dee2e6;
  padding-bottom: 10px;
  font-size: 16px;
  font-weight: bold;
}

.result-content {
  white-space: pre-line;
  font-size: 14px;
  color: #6c757d;
  line-height: 1.4;
}

.result-content-vertical {
  white-space: pre-line;
  font-size: 13px;
  color: #6c757d;
  line-height: 1.5;
  flex: 1;
  overflow-y: auto;
}

.tenpai-result {
  grid-column: 1 / -1;
  background: #fff3cd;
  border-color: #ffeaa7;
}

.result-box-vertical.tenpai-result {
  background: #fff3cd;
  border-color: #ffeaa7;
}

.tenpai-result h4 {
  color: #856404;
}

.tenpai-result .result-content {
  color: #856404;
}

.tenpai-result .result-content-vertical {
  color: #856404;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .players-section {
    flex-direction: column;
  }
  
  .settings-row {
    flex-direction: column;
  }
  
  .results-grid {
    grid-template-columns: 1fr;
  }
  
  .results-grid-vertical {
    flex-direction: column;
    gap: 10px;
  }
  
  .result-box-vertical {
    min-height: 200px;
  }
}

@media (max-width: 1200px) {
  .results-grid-vertical {
    gap: 10px;
  }
  
  .result-content-vertical {
    font-size: 12px;
  }
}
</style>
