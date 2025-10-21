<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>⚡mazElectro⚡</title>
    <style>
        body {
            box-sizing: border-box;
            margin: 0;
            padding: 20px;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #0a1428;
            background-image: 
                /* Deep space gradient base */
                radial-gradient(ellipse at 20% 30%, rgba(15, 25, 60, 0.8) 0%, transparent 50%),
                radial-gradient(ellipse at 80% 70%, rgba(25, 35, 80, 0.6) 0%, transparent 50%),
                radial-gradient(ellipse at 40% 80%, rgba(35, 45, 100, 0.4) 0%, transparent 50%),
                linear-gradient(135deg, #0a1428 0%, #0f1a35 25%, #1a2e52 50%, #2a3e72 75%, #1a2e52 100%),
                
                /* Advanced circuit board pattern */
                repeating-linear-gradient(0deg, 
                    transparent 0px, 
                    transparent 45px, 
                    rgba(100, 150, 255, 0.15) 46px, 
                    rgba(120, 170, 255, 0.8) 47px, 
                    rgba(140, 190, 255, 1) 48px, 
                    rgba(120, 170, 255, 0.8) 49px, 
                    rgba(100, 150, 255, 0.15) 50px, 
                    transparent 51px, 
                    transparent 120px),
                    
                repeating-linear-gradient(90deg, 
                    transparent 0px, 
                    transparent 65px, 
                    rgba(80, 130, 255, 0.1) 66px, 
                    rgba(100, 150, 255, 0.6) 67px, 
                    rgba(120, 170, 255, 0.9) 68px, 
                    rgba(140, 190, 255, 1) 69px, 
                    rgba(120, 170, 255, 0.9) 70px, 
                    rgba(100, 150, 255, 0.6) 71px, 
                    rgba(80, 130, 255, 0.1) 72px, 
                    transparent 73px, 
                    transparent 180px);
            background-size: 
                800px 600px, 600px 800px, 400px 500px, 100% 100%,
                150px 150px, 
                200px 200px;
            background-attachment: fixed;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            color: white;
            position: relative;
            overflow-x: hidden;
            animation: circuitPulse 25s ease-in-out infinite;
        }

        @keyframes circuitPulse {
            0%, 100% { 
                filter: brightness(0.85) contrast(1.15) saturate(1.1);
            }
            50% { 
                filter: brightness(1.15) contrast(1.35) saturate(1.5);
            }
        }

        .setup-container {
            background: rgba(20, 20, 40, 0.95);
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 40px;
            box-shadow: 
                0 10px 40px rgba(0, 0, 0, 0.7),
                0 0 20px rgba(255, 255, 0, 0.2),
                inset 0 1px 0 rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 0, 0.3);
            text-align: center;
            max-width: 900px;
            width: 100%;
        }

        .controller-container {
            background: rgba(20, 20, 40, 0.95);
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 30px;
            box-shadow: 
                0 10px 40px rgba(0, 0, 0, 0.7),
                0 0 20px rgba(255, 255, 0, 0.2),
                inset 0 1px 0 rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 0, 0.3);
            text-align: center;
            max-width: 400px;
            width: 100%;
            margin: 0 auto;
        }

        .game-title {
            font-size: 3.5rem;
            font-weight: bold;
            margin: 0 0 30px 0;
            background: linear-gradient(45deg, #ffff00, #ff8c00, #ff0080);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255, 255, 0, 0.5);
            animation: titleGlow 3s ease-in-out infinite alternate;
        }

        .controller-title {
            font-size: 2.5rem;
            font-weight: bold;
            margin: 0 0 20px 0;
            background: linear-gradient(45deg, #ffff00, #ff8c00, #ff0080);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255, 255, 0, 0.5);
            animation: titleGlow 3s ease-in-out infinite alternate;
        }

        @keyframes titleGlow {
            0% { filter: brightness(1) drop-shadow(0 0 10px rgba(255, 255, 0, 0.3)); }
            100% { filter: brightness(1.2) drop-shadow(0 0 20px rgba(255, 255, 0, 0.6)); }
        }

        .intro-section {
            background: rgba(30, 30, 60, 0.8);
            border-radius: 20px;
            padding: 25px;
            margin: 25px 0;
            text-align: left;
            border: 1px solid rgba(255, 255, 0, 0.3);
            box-shadow: 
                0 5px 20px rgba(0, 0, 0, 0.4),
                inset 0 0 20px rgba(255, 255, 0, 0.05);
        }

        .intro-section h3 {
            color: #ffff00;
            font-size: 1.5rem;
            margin: 0 0 15px 0;
            text-align: center;
            text-shadow: 0 0 10px rgba(255, 255, 0, 0.5);
        }

        .intro-section p {
            text-align: center;
            color: rgba(255, 255, 255, 0.9);
            font-size: 1.1rem;
            margin: 0;
        }

        .rules-list {
            list-style: none;
            padding: 0;
        }

        .rules-list li {
            margin: 12px 0;
            padding: 10px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            color: rgba(255, 255, 255, 0.9);
            font-size: 1rem;
        }

        .players-section {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
            margin: 25px 0;
        }

        .player-card {
            background: rgba(30, 30, 60, 0.8);
            border-radius: 20px;
            padding: 20px;
            border: 2px solid rgba(255, 255, 0, 0.4);
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 
                0 5px 20px rgba(0, 0, 0, 0.3),
                inset 0 0 15px rgba(255, 255, 0, 0.1);
        }

        .player-card:hover {
            border-color: #ff8c00;
            transform: translateY(-3px);
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 15px rgba(255, 140, 0, 0.3);
        }

        .player-card.selected {
            border-color: #4A90E2;
            background: rgba(74, 144, 226, 0.15);
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 20px rgba(74, 144, 226, 0.5);
        }

        .player-emoji {
            font-size: 2rem;
            margin-bottom: 10px;
        }

        .player-name {
            font-weight: bold;
            margin: 10px 0;
            color: #ffff00;
        }

        .player-input {
            background: rgba(20, 20, 40, 0.9);
            border: 1px solid rgba(255, 255, 0, 0.5);
            border-radius: 8px;
            padding: 6px 10px;
            color: white;
            width: auto;
            min-width: 80px;
            max-width: 140px;
            font-size: 0.9rem;
            text-align: center;
            box-shadow: 
                inset 0 2px 8px rgba(0, 0, 0, 0.4),
                0 0 15px rgba(255, 255, 0, 0.1);
        }

        .player-input::placeholder {
            color: rgba(255, 255, 0, 0.6);
        }

        .player-input:focus {
            outline: none;
            border-color: #ff8c00;
            box-shadow: 
                inset 0 2px 8px rgba(0, 0, 0, 0.4),
                0 0 20px rgba(255, 140, 0, 0.4);
        }

        .difficulty-section {
            margin: 25px 0;
        }

        .difficulty-buttons {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .difficulty-btn {
            background: linear-gradient(135deg, rgba(30, 30, 60, 0.9), rgba(50, 50, 80, 0.9));
            border: 2px solid rgba(255, 255, 0, 0.5);
            border-radius: 20px;
            color: white;
            padding: 18px 12px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 
                0 5px 20px rgba(0, 0, 0, 0.3),
                inset 0 0 15px rgba(255, 255, 0, 0.1);
        }

        .difficulty-btn:hover {
            transform: translateY(-3px);
            border-color: #ff8c00;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 25px rgba(255, 140, 0, 0.4),
                inset 0 0 20px rgba(255, 140, 0, 0.1);
        }

        .difficulty-btn.selected {
            border-color: #4A90E2;
            background: linear-gradient(135deg, rgba(74, 144, 226, 0.2), rgba(74, 144, 226, 0.1));
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 30px rgba(74, 144, 226, 0.5),
                inset 0 0 25px rgba(74, 144, 226, 0.15);
        }

        .difficulty-btn.easy { 
            border-color: rgba(0, 255, 127, 0.5);
        }
        .difficulty-btn.easy:hover, .difficulty-btn.easy.selected { 
            border-color: #00ff7f;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 25px rgba(0, 255, 127, 0.4);
        }
        
        .difficulty-btn.medium { 
            border-color: rgba(255, 255, 0, 0.5);
        }
        .difficulty-btn.medium:hover, .difficulty-btn.medium.selected { 
            border-color: #ffff00;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 25px rgba(255, 255, 0, 0.4);
        }
        
        .difficulty-btn.hard { 
            border-color: rgba(255, 69, 0, 0.5);
        }
        .difficulty-btn.hard:hover, .difficulty-btn.hard.selected { 
            border-color: #ff4500;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 25px rgba(255, 69, 0, 0.4);
        }
        
        .difficulty-btn.expert { 
            border-color: rgba(138, 43, 226, 0.5);
        }
        .difficulty-btn.expert:hover, .difficulty-btn.expert.selected { 
            border-color: #8a2be2;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 25px rgba(138, 43, 226, 0.4);
        }

        .map-info {
            text-align: center;
            margin: 15px 0;
            padding: 15px;
            background: rgba(30, 30, 60, 0.6);
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 0, 0.3);
        }

        .map-info p {
            margin: 0;
            font-size: 1.1rem;
            color: rgba(255, 255, 255, 0.9);
        }

        .map-info span {
            color: #ffff00;
            font-weight: bold;
            text-shadow: 0 0 8px rgba(255, 255, 0, 0.5);
        }

        .start-btn {
            background: linear-gradient(45deg, #ffff00, #ff8c00);
            color: #000;
            border: 2px solid #ffff00;
            padding: 22px 45px;
            border-radius: 35px;
            font-size: 1.5rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 40px rgba(255, 255, 0, 0.4),
                inset 0 0 25px rgba(255, 255, 255, 0.2);
            margin: 25px 0;
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
        }

        .start-btn:hover {
            transform: translateY(-4px);
            box-shadow: 
                0 12px 30px rgba(0, 0, 0, 0.5),
                0 0 50px rgba(255, 255, 0, 0.6),
                0 0 80px rgba(255, 140, 0, 0.3),
                inset 0 0 30px rgba(255, 255, 255, 0.3);
        }

        .qr-container {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 25px;
            margin: 25px 0;
            flex-wrap: wrap;
        }

        #qrCode {
            border: 3px solid #ffff00;
            border-radius: 15px;
            background: white;
            padding: 15px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.4);
        }

        .qr-info {
            text-align: center;
            max-width: 220px;
        }

        .qr-info p {
            margin: 8px 0;
            font-size: 0.95rem;
            color: rgba(255, 255, 255, 0.9);
        }

        .connection-status {
            margin-top: 10px;
            font-weight: bold;
            color: #00ff7f;
            text-shadow: 0 0 10px rgba(0, 255, 127, 0.5);
        }

        .slide {
            display: none;
            width: 100%;
            max-width: 900px;
        }

        .slide.active {
            display: block;
        }

        .controller-slide {
            display: none;
            width: 100%;
            max-width: 400px;
        }

        .controller-slide.active {
            display: block;
        }

        /* Controller Specific Styles */
        .coordinate-display {
            background: rgba(30, 30, 60, 0.8);
            border-radius: 20px;
            padding: 20px;
            margin: 20px 0;
            border: 2px solid rgba(255, 255, 0, 0.4);
            text-align: center;
        }

        .coordinate-text {
            font-size: 1.5rem;
            color: #ffff00;
            font-weight: bold;
            margin: 10px 0;
            text-shadow: 0 0 10px rgba(255, 255, 0, 0.5);
        }

        .checkpoint-info {
            background: rgba(30, 30, 60, 0.6);
            border-radius: 15px;
            padding: 15px;
            margin: 15px 0;
            border: 1px solid rgba(255, 255, 0, 0.3);
        }

        .checkpoint-list {
            display: grid;
            gap: 10px;
            margin: 15px 0;
        }

        .checkpoint-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: rgba(20, 20, 40, 0.8);
            padding: 10px 15px;
            border-radius: 10px;
            border: 1px solid rgba(255, 255, 0, 0.3);
        }

        .checkpoint-item.collected {
            background: rgba(0, 255, 127, 0.2);
            border-color: #00ff7f;
        }

        .checkpoint-emoji {
            font-size: 1.2rem;
            margin-right: 10px;
        }

        .checkpoint-coords {
            font-size: 0.9rem;
            color: #ffff00;
            font-weight: bold;
        }

        .controls-container {
            margin: 30px 0;
        }

        .dpad-container {
            display: grid;
            grid-template-areas: 
                ". up ."
                "left center right"
                ". down .";
            grid-template-columns: 1fr 1fr 1fr;
            grid-template-rows: 1fr 1fr 1fr;
            gap: 10px;
            max-width: 200px;
            margin: 0 auto;
        }

        .control-btn {
            background: linear-gradient(135deg, rgba(30, 30, 60, 0.9), rgba(50, 50, 80, 0.9));
            border: 2px solid rgba(255, 255, 0, 0.5);
            border-radius: 15px;
            color: #ffff00;
            padding: 20px;
            font-size: 1.5rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 
                0 5px 20px rgba(0, 0, 0, 0.3),
                inset 0 0 15px rgba(255, 255, 0, 0.1);
            user-select: none;
            touch-action: manipulation;
        }

        .control-btn:hover, .control-btn:active {
            transform: translateY(-2px);
            border-color: #ff8c00;
            color: #ff8c00;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.4),
                0 0 20px rgba(255, 140, 0, 0.4);
        }

        .control-btn.up { grid-area: up; }
        .control-btn.down { grid-area: down; }
        .control-btn.left { grid-area: left; }
        .control-btn.right { grid-area: right; }
        .control-btn.center { 
            grid-area: center; 
            background: rgba(20, 20, 40, 0.8);
            border: 1px solid rgba(255, 255, 0, 0.2);
            cursor: default;
            font-size: 1rem;
            color: rgba(255, 255, 255, 0.6);
        }

        .status-display {
            background: rgba(30, 30, 60, 0.8);
            border-radius: 15px;
            padding: 15px;
            margin: 20px 0;
            border: 1px solid rgba(255, 255, 0, 0.3);
            text-align: center;
        }

        .status-text {
            color: #ffff00;
            font-weight: bold;
            font-size: 1.1rem;
            text-shadow: 0 0 8px rgba(255, 255, 0, 0.5);
        }

        .game-container {
            background: rgba(20, 20, 40, 0.95);
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 30px;
            box-shadow: 
                0 10px 40px rgba(0, 0, 0, 0.7),
                0 0 20px rgba(255, 255, 0, 0.2),
                inset 0 1px 0 rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 0, 0.3);
            text-align: center;
            max-width: 100%;
            width: 100%;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .maze-container {
            display: flex;
            align-items: center;
            justify-content: center;
            border: 3px solid rgba(255, 255, 0, 0.6);
            border-radius: 25px;
            background: linear-gradient(135deg, rgba(10, 10, 20, 0.98), rgba(20, 20, 40, 0.98));
            padding: 25px;
            margin: 20px auto;
            box-shadow: 
                0 20px 50px rgba(0, 0, 0, 0.8), 
                inset 0 0 30px rgba(0, 0, 0, 0.6),
                0 0 30px rgba(255, 255, 0, 0.3);
            position: relative;
            max-width: 90vw;
            max-height: 70vh;
            overflow: visible;
        }

        .fullscreen-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: linear-gradient(135deg, rgba(5, 5, 15, 0.99), rgba(15, 15, 30, 0.99));
            backdrop-filter: blur(15px);
            z-index: 1000;
            display: none;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .fullscreen-overlay.show {
            display: flex;
        }

        .fullscreen-maze-container {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 100%;
            height: 100%;
            padding: 20px;
            box-sizing: border-box;
        }

        .maze {
            display: grid;
            grid-template-columns: repeat(15, 25px);
            grid-template-rows: repeat(15, 25px);
            gap: 1px;
            background: linear-gradient(135deg, rgba(5, 5, 15, 0.98), rgba(15, 15, 30, 0.98));
            padding: 20px;
            border-radius: 20px;
            box-shadow: 
                inset 0 0 25px rgba(0, 0, 0, 0.8),
                inset 0 0 50px rgba(0, 0, 0, 0.5),
                0 0 40px rgba(255, 255, 0, 0.2);
            position: relative;
            margin: 0 auto;
        }

        .fullscreen-maze {
            display: grid;
            gap: 1px;
            background: linear-gradient(135deg, rgba(5, 5, 15, 0.98), rgba(15, 15, 30, 0.98));
            padding: 30px;
            border-radius: 25px;
            box-shadow: 
                0 30px 100px rgba(0, 0, 0, 0.9),
                inset 0 0 50px rgba(0, 0, 0, 0.8),
                inset 0 0 100px rgba(0, 0, 0, 0.6),
                0 0 60px rgba(255, 255, 0, 0.5);
            border: 3px solid rgba(255, 255, 0, 0.6);
            position: relative;
            margin: 0 auto;
            max-width: 90vw;
            max-height: 90vh;
        }

        .fullscreen-controls {
            position: fixed;
            top: 25px;
            right: 25px;
            z-index: 1001;
            display: flex;
            gap: 20px;
        }

        .fullscreen-btn {
            background: linear-gradient(135deg, rgba(30, 30, 60, 0.95), rgba(50, 50, 80, 0.95));
            border: 2px solid rgba(255, 255, 0, 0.5);
            border-radius: 20px;
            color: #ffff00;
            padding: 15px 25px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 
                0 5px 20px rgba(0, 0, 0, 0.4),
                0 0 15px rgba(255, 255, 0, 0.2);
            backdrop-filter: blur(15px);
            text-shadow: 0 0 8px rgba(255, 255, 0, 0.5);
        }

        .fullscreen-btn:hover {
            transform: translateY(-3px);
            border-color: #ff8c00;
            color: #ff8c00;
            box-shadow: 
                0 8px 25px rgba(0, 0, 0, 0.5),
                0 0 20px rgba(255, 140, 0, 0.4);
            text-shadow: 0 0 12px rgba(255, 140, 0, 0.6);
        }

        .maze-controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 20px 0;
            flex-wrap: wrap;
        }

        .cell {
            width: 25px;
            height: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 16px;
            font-weight: bold;
            border-radius: 3px;
            position: relative;
            transition: all 0.2s ease;
        }

        .wall {
            background: #333333;
            border: 1px solid #444444;
            box-shadow: 
                inset 0 0 5px rgba(0, 0, 0, 0.5),
                0 1px 2px rgba(0, 0, 0, 0.3);
            position: relative;
            overflow: hidden;
        }

        .path {
            background: #ffffff;
            border: 2px solid #808080;
            box-shadow: 
                inset 0 0 8px rgba(128, 128, 128, 0.3), 
                0 1px 3px rgba(0, 0, 0, 0.2);
            position: relative;
            overflow: hidden;
        }

        .player {
            background: #ffff00;
            color: black;
            border: 1px solid #cccc00;
            position: relative;
            overflow: hidden;
        }

        .goal {
            background: radial-gradient(circle at 35% 35%, #ff0000 0%, #cc0000 40%, #990000 80%, #660000 100%);
            color: white;
            animation: goalPulse 2.5s ease-in-out infinite alternate;
            box-shadow: 
                0 0 30px rgba(255, 0, 0, 0.9), 
                0 0 60px rgba(255, 0, 0, 0.5),
                0 0 90px rgba(255, 0, 0, 0.3),
                inset 0 0 25px rgba(255, 255, 255, 0.3),
                inset 2px 2px 12px rgba(255, 255, 255, 0.2);
            border: 2px solid rgba(255, 0, 0, 0.8);
            position: relative;
            overflow: hidden;
        }

        @keyframes goalPulse {
            0% { 
                box-shadow: 
                    0 0 30px rgba(255, 0, 0, 0.9), 
                    0 0 60px rgba(255, 0, 0, 0.5),
                    inset 0 0 25px rgba(255, 255, 255, 0.3);
            }
            100% { 
                box-shadow: 
                    0 0 40px rgba(255, 0, 0, 1), 
                    0 0 80px rgba(255, 0, 0, 0.7),
                    0 0 120px rgba(255, 0, 0, 0.4),
                    inset 0 0 30px rgba(255, 255, 255, 0.4);
            }
        }

        .checkpoint {
            position: relative;
            overflow: hidden;
            border: 2px solid;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .checkpoint.green {
            background: #00ff7f;
            border-color: #2ed573;
            color: #000;
        }

        .checkpoint.yellow {
            background: #ffa502;
            border-color: #ff6348;
            color: #000;
        }

        .checkpoint.red {
            background: #ff4757;
            border-color: #ff3742;
            color: #fff;
        }

        .physics-element {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 1.2em;
            z-index: 2;
        }

        .physics-element.hard {
            font-size: 1.6em;
            font-weight: bold;
        }

        .physics-element.expert {
            font-size: 1.8em;
            font-weight: bold;
        }

        .checkpoint.collected {
            background: #ffffff;
            border: 2px solid #808080;
            box-shadow: 
                inset 0 0 8px rgba(128, 128, 128, 0.3), 
                0 1px 3px rgba(0, 0, 0, 0.2);
        }

        .status {
            font-size: 1.3rem;
            font-weight: bold;
            margin: 20px 0;
            min-height: 35px;
            color: #ffff00;
            text-shadow: 0 0 10px rgba(255, 255, 0, 0.5);
        }

        .timer-display {
            background: rgba(30, 30, 60, 0.8);
            border-radius: 20px;
            padding: 15px 25px;
            margin: 15px 0;
            border: 2px solid rgba(255, 255, 0, 0.4);
            text-align: center;
            box-shadow: 
                0 5px 20px rgba(0, 0, 0, 0.3),
                inset 0 0 15px rgba(255, 255, 0, 0.1);
        }

        .timer-text {
            font-size: 1.4rem;
            font-weight: bold;
            color: #ffff00;
            text-shadow: 0 0 10px rgba(255, 255, 0, 0.5);
        }

        .success {
            color: #00ff7f;
            animation: successBounce 0.6s ease-in-out;
            text-shadow: 0 0 15px rgba(0, 255, 127, 0.8);
        }

        @keyframes successBounce {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-12px) scale(1.05); }
        }

        .reset-btn {
            background: linear-gradient(45deg, #ff4757, #ff3742);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 30px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }

        .popup-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            animation: fadeIn 0.4s ease-in-out;
            backdrop-filter: blur(10px);
        }

        .popup-overlay.show {
            display: flex;
        }

        .freeze-popup {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            animation: fadeIn 0.3s ease-in-out;
            backdrop-filter: blur(15px);
        }

        .freeze-popup.show {
            display: flex;
        }

        .countdown-popup {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 3000;
            animation: fadeIn 0.3s ease-in-out;
            backdrop-filter: blur(20px);
        }

        .countdown-popup.show {
            display: flex;
        }

        .countdown-modal {
            background: linear-gradient(135deg, #ffff00 0%, #ff8c00 50%, #ff0080 100%);
            border-radius: 40px;
            padding: 80px 60px;
            text-align: center;
            box-shadow: 
                0 40px 120px rgba(0, 0, 0, 0.9),
                0 0 80px rgba(255, 255, 0, 0.8),
                inset 0 0 40px rgba(255, 255, 255, 0.3);
            transform: scale(0.8);
            animation: countdownPopIn 0.6s ease-out forwards;
            max-width: 600px;
            width: 90%;
            border: 6px solid rgba(255, 255, 255, 0.5);
        }

        .countdown-number {
            font-size: 8rem;
            font-weight: bold;
            color: #000;
            margin: 40px 0;
            text-shadow: 
                4px 4px 12px rgba(255, 255, 255, 0.8),
                0 0 40px rgba(255, 255, 255, 0.6);
            animation: countdownPulse 1s ease-in-out;
            letter-spacing: 8px;
        }

        .countdown-message {
            font-size: 2.5rem;
            color: #000;
            margin: 30px 0;
            text-shadow: 2px 2px 8px rgba(255, 255, 255, 0.6);
            font-weight: bold;
        }

        @keyframes countdownPopIn {
            0% { 
                transform: scale(0.3) rotate(-20deg); 
                opacity: 0; 
            }
            50% { 
                transform: scale(1.2) rotate(10deg); 
            }
            100% { 
                transform: scale(1) rotate(0deg); 
                opacity: 1; 
            }
        }

        @keyframes countdownPulse {
            0% { 
                transform: scale(1); 
                text-shadow: 
                    4px 4px 12px rgba(255, 255, 255, 0.8),
                    0 0 40px rgba(255, 255, 255, 0.6);
            }
            50% { 
                transform: scale(1.3); 
                text-shadow: 
                    4px 4px 12px rgba(255, 255, 255, 0.8),
                    0 0 80px rgba(255, 255, 255, 0.9),
                    0 0 120px rgba(255, 255, 255, 0.7);
            }
            100% { 
                transform: scale(1); 
                text-shadow: 
                    4px 4px 12px rgba(255, 255, 255, 0.8),
                    0 0 40px rgba(255, 255, 255, 0.6);
            }
        }

        .freeze-modal {
            background: linear-gradient(135deg, #ff4757 0%, #ff3742 50%, #c44569 100%);
            border-radius: 30px;
            padding: 60px 40px;
            text-align: center;
            box-shadow: 
                0 30px 100px rgba(0, 0, 0, 0.8),
                0 0 50px rgba(255, 71, 87, 0.6),
                inset 0 0 30px rgba(255, 255, 255, 0.2);
            transform: scale(0.8);
            animation: freezePopIn 0.5s ease-out forwards;
            max-width: 500px;
            width: 90%;
            border: 4px solid rgba(255, 255, 255, 0.4);
        }

        .freeze-modal.green {
            background: linear-gradient(135deg, #00ff7f 0%, #2ed573 50%, #1e90ff 100%);
            box-shadow: 
                0 30px 100px rgba(0, 0, 0, 0.8),
                0 0 50px rgba(0, 255, 127, 0.8),
                inset 0 0 30px rgba(255, 255, 255, 0.2);
        }

        .freeze-modal.yellow {
            background: linear-gradient(135deg, #ffa502 0%, #ff6348 50%, #ff4757 100%);
            box-shadow: 
                0 30px 100px rgba(0, 0, 0, 0.8),
                0 0 50px rgba(255, 165, 2, 0.6),
                inset 0 0 30px rgba(255, 255, 255, 0.2);
        }

        .freeze-title {
            font-size: 3.5rem;
            font-weight: bold;
            color: white;
            margin: 0 0 30px 0;
            text-shadow: 
                3px 3px 8px rgba(0, 0, 0, 0.8),
                0 0 20px rgba(255, 255, 255, 0.3);
            animation: cardGlow 2s ease-in-out infinite alternate;
            letter-spacing: 3px;
        }

        .freeze-message {
            font-size: 2rem;
            color: white;
            margin: 30px 0;
            text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.8);
            font-weight: bold;
        }

        .freeze-timer {
            font-size: 4rem;
            color: white;
            margin: 30px 0;
            text-shadow: 
                3px 3px 8px rgba(0, 0, 0, 0.8),
                0 0 30px rgba(255, 255, 255, 0.5);
            animation: timerPulse 1s ease-in-out infinite;
            font-weight: bold;
        }

        @keyframes freezePopIn {
            0% { 
                transform: scale(0.5) rotate(-15deg); 
                opacity: 0; 
            }
            50% { 
                transform: scale(1.1) rotate(5deg); 
            }
            100% { 
                transform: scale(1) rotate(0deg); 
                opacity: 1; 
            }
        }

        @keyframes cardGlow {
            0% { 
                text-shadow: 
                    3px 3px 8px rgba(0, 0, 0, 0.8),
                    0 0 20px rgba(255, 255, 255, 0.3);
            }
            100% { 
                text-shadow: 
                    3px 3px 8px rgba(0, 0, 0, 0.8),
                    0 0 40px rgba(255, 255, 255, 0.6),
                    0 0 60px rgba(255, 255, 255, 0.4);
            }
        }

        @keyframes timerPulse {
            0%, 100% { 
                transform: scale(1); 
                text-shadow: 
                    3px 3px 8px rgba(0, 0, 0, 0.8),
                    0 0 30px rgba(255, 255, 255, 0.5);
            }
            50% { 
                transform: scale(1.1); 
                text-shadow: 
                    3px 3px 8px rgba(0, 0, 0, 0.8),
                    0 0 50px rgba(255, 255, 255, 0.8),
                    0 0 80px rgba(255, 255, 255, 0.6);
            }
        }

        .popup-modal {
            background: linear-gradient(135deg, #ffff00 0%, #ff8c00 100%);
            border-radius: 25px;
            padding: 50px;
            text-align: center;
            box-shadow: 0 25px 80px rgba(0, 0, 0, 0.6);
            transform: scale(0.8);
            animation: popIn 0.6s ease-out forwards;
            max-width: 450px;
            width: 90%;
            border: 3px solid rgba(255, 255, 255, 0.3);
        }

        .popup-title {
            font-size: 2.8rem;
            font-weight: bold;
            color: #000;
            margin: 0 0 25px 0;
            text-shadow: 2px 2px 6px rgba(255, 255, 255, 0.4);
            animation: glow 2.5s ease-in-out infinite alternate;
        }

        .popup-message {
            font-size: 1.6rem;
            color: #000;
            margin: 25px 0;
            text-shadow: 1px 1px 3px rgba(255, 255, 255, 0.4);
        }

        .popup-emoji {
            font-size: 4.5rem;
            margin: 25px 0;
            animation: bounce 1.2s ease-in-out infinite;
        }

        .popup-btn {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 18px 35px;
            border-radius: 30px;
            font-size: 1.3rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
            margin: 12px;
        }

        .popup-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.4);
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes popIn {
            0% { transform: scale(0.8) rotate(-12deg); opacity: 0; }
            50% { transform: scale(1.08) rotate(3deg); }
            100% { transform: scale(1) rotate(0deg); opacity: 1; }
        }

        @keyframes glow {
            from { text-shadow: 2px 2px 6px rgba(255, 255, 255, 0.4), 0 0 15px rgba(0, 0, 0, 0.5); }
            to { text-shadow: 2px 2px 6px rgba(255, 255, 255, 0.4), 0 0 25px rgba(0, 0, 0, 0.8), 0 0 40px rgba(0, 0, 0, 0.6); }
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        @media (max-width: 768px) {
            .game-title {
                font-size: 2.5rem;
            }
            
            .controller-title {
                font-size: 2rem;
            }
            
            .setup-container, .controller-container {
                padding: 25px;
            }
            
            .players-section {
                grid-template-columns: 1fr;
            }
            
            .difficulty-buttons {
                grid-template-columns: repeat(2, 1fr);
            }

            .maze {
                grid-template-columns: repeat(15, 22px);
                grid-template-rows: repeat(15, 22px);
                gap: 1px;
                padding: 8px;
            }
            
            .cell {
                width: 22px;
                height: 22px;
                font-size: 15px;
            }

            .popup-title {
                font-size: 2.2rem;
            }

            .popup-message {
                font-size: 1.3rem;
            }

            .popup-emoji {
                font-size: 3.5rem;
            }

            .dpad-container {
                max-width: 180px;
            }

            .control-btn {
                padding: 15px;
                font-size: 1.3rem;
            }
        }
    </style>
</head>
<body>
    <!-- Main Menu Slide -->
    <div class="slide active" id="mainMenuSlide">
        <div class="setup-container">
            <h1 class="game-title">⚡mazElectro⚡</h1>
            
            <div class="intro-section">
                <h3>🧩 Welcome to the Ultimate Maze Challenge!</h3>
                <p>Navigate through ultra-complex mazes with maximum wall density and intricate pathways!</p>
            </div>

            <div class="intro-section">
                <h3>🎮 Game Rules</h3>
                <ul class="rules-list">
                    <li>🕹️ Navigate through challenging arcade-style mazes</li>
                    <li>⚡ Collect colored circles: Green (easy), Yellow (medium), Red (hard)</li>
                    <li>🎯 Find the optimal path to reach the goal efficiently</li>
                    <li>🔄 Use strategy - some paths lead to dead ends, others to victory</li>
                    <li>⌨️ Control with arrow keys, WASD, or mobile controller</li>
                    <li>🏆 Complete all difficulty levels to become the MAZELECTRO champion!</li>
                </ul>
            </div>

            <div class="difficulty-buttons" style="margin: 40px 0;">
                <button class="start-btn" onclick="showSetupSlide()" style="margin: 15px;">
                    🕹️ PLAY ARCADE 🕹️
                </button>
                <button class="start-btn" onclick="showControllerSetup()" style="margin: 15px; background: linear-gradient(45deg, #667eea, #764ba2);">
                    📱 MOBILE CONTROLLER 📱
                </button>
            </div>
        </div>
    </div>

    <!-- Controller Setup Slide (Desktop) -->
    <div class="slide" id="controllerSetupDesktopSlide">
        <div class="setup-container">
            <h1 class="game-title">📱 MOBILE CONTROLLER</h1>
            
            <div class="intro-section">
                <h3>📱 Multiplayer Setup</h3>
                <p>Scan this QR code with your phone to use it as a wireless controller!</p>
                <div class="qr-container">
                    <div id="qrCode"></div>
                    <div class="qr-info">
                        <p><strong>Scan with your phone camera</strong></p>
                        <p>Phone becomes your controller!</p>
                        <div class="connection-status">
                            📱 Controllers: <span id="controllerCount">1</span> connected ✅
                        </div>
                    </div>
                </div>
                <button class="difficulty-btn" onclick="generateQR()" style="margin: 10px;">🔄 Refresh QR Code</button>
            </div>

            <div class="intro-section">
                <h3>🎮 How It Works</h3>
                <ul class="rules-list">
                    <li>📱 Scan the QR code with your phone's camera</li>
                    <li>🎮 Your phone opens the controller interface</li>
                    <li>🕹️ Use the on-screen D-pad to control your character</li>
                    <li>📍 See your coordinates and game status on mobile</li>
                    <li>⚡ Collect colored circles and reach the goal!</li>
                    <li>🏆 Perfect for multiplayer gaming sessions!</li>
                </ul>
            </div>

            <div class="difficulty-buttons" style="margin: 40px 0;">
                <button class="start-btn" onclick="backToMainMenu()" style="margin: 15px; background: linear-gradient(45deg, #ff4757, #ff3742);">
                    🔙 BACK TO MENU
                </button>
            </div>
        </div>
    </div>

    <!-- Game Setup Slide -->
    <div class="slide" id="setupSlide">
        <div class="setup-container">
            <h1 class="game-title">⚡mazElectro⚡</h1>

            <div class="intro-section">
                <h3>👥 Select Your Player</h3>
                <div class="players-section">
                    <div class="player-card selected" onclick="selectPlayer(1)">
                        <div class="player-emoji">🟡</div>
                        <div class="player-name">Player 1</div>
                        <input type="text" class="player-input" placeholder="Enter name" id="player1Name" value="Pac-Man">
                    </div>
                    <div class="player-card" onclick="selectPlayer(2)">
                        <div class="player-emoji">🔴</div>
                        <div class="player-name">Player 2</div>
                        <input type="text" class="player-input" placeholder="Enter name" id="player2Name" value="Ms. Pac-Man">
                    </div>
                    <div class="player-card" onclick="selectPlayer(3)">
                        <div class="player-emoji">🟢</div>
                        <div class="player-name">Player 3</div>
                        <input type="text" class="player-input" placeholder="Enter name" id="player3Name" value="Pac-Jr">
                    </div>
                </div>
            </div>

            <div class="difficulty-section">
                <div class="intro-section">
                    <h3>⚡ Level</h3>
                    <div class="difficulty-buttons">
                        <button class="difficulty-btn easy selected" onclick="selectDifficulty('easy')">
                            🟢 EASY<br>15x15 Ultra-Complex
                        </button>
                        <button class="difficulty-btn medium" onclick="selectDifficulty('medium')">
                            🟡 MEDIUM<br>21x21 Extreme
                        </button>
                        <button class="difficulty-btn hard" onclick="selectDifficulty('hard')">
                            🔴 HARD<br>27x27 Insane
                        </button>
                        <button class="difficulty-btn expert" onclick="selectDifficulty('expert')">
                            🟣 EXPERT<br>33x33 Nightmare
                        </button>
                    </div>
                </div>
            </div>

            <div class="difficulty-section">
                <div class="intro-section">
                    <h3>🗺️ Select Map</h3>
                    <div class="map-info">
                        <p>🗺️ Current: <span id="currentMapName">Ultra-Complex Winding Maze</span></p>
                    </div>
                    <div class="difficulty-buttons">
                        <button class="difficulty-btn selected" onclick="selectMap('map1')" id="map1Btn">
                            MAP 1<br><span id="map1Name">Ultra-Complex Winding Maze</span>
                        </button>
                        <button class="difficulty-btn" onclick="selectMap('map2')" id="map2Btn">
                            MAP 2<br><span id="map2Name">Ultra-Complex Spiral Maze</span>
                        </button>
                    </div>
                </div>
            </div>

            <div class="difficulty-buttons" style="margin: 40px 0;">
                <button class="start-btn" onclick="startGame()" id="startButton" style="margin: 15px;">
                    🕹️ START ARCADE 🕹️
                </button>
                <button class="start-btn" onclick="backToMainMenu()" style="margin: 15px; background: linear-gradient(45deg, #ff4757, #ff3742);">
                    🔙 BACK TO MENU
                </button>
            </div>
        </div>
    </div>

    <!-- Slide 2: Game Play (Desktop) -->
    <div class="slide" id="gameSlide">
        <div class="game-container">
            <h1 id="gameTitle">🟡Pac-Man - MAZELECTRO🟡</h1>
            
            <div class="status" id="status">Pac-Man, navigate the ultra-complex arcade maze!</div>
            



            
            <div class="maze-container" id="mazeContainer">
                <div class="maze" id="maze">
                    <!-- Maze cells will be generated here -->
                </div>
            </div>

            <div class="maze-controls">
                <button class="fullscreen-btn" onclick="toggleFullscreen()">🔍 FULLSCREEN MAZE 🔍</button>
            </div>
            

            
            <button class="reset-btn" onclick="backToSetup()">🔙 Back to Setup</button>
        </div>
    </div>

    <!-- Mobile Controller Slides -->
    <div class="controller-slide" id="controllerSetupSlide">
        <div class="controller-container">
            <h1 class="controller-title">📱 mazElectro Controller</h1>
            
            <div class="intro-section">
                <h3>🎮 Mobile Controller Setup</h3>
                <p>Choose your player, level, and map to start navigating with coordinates!</p>
            </div>

            <div class="intro-section">
                <h3>👥 Select Your Player</h3>
                <div class="players-section">
                    <div class="player-card selected" onclick="selectControllerPlayer(1)">
                        <div class="player-emoji">🟡</div>
                        <div class="player-name">Player 1</div>
                        <input type="text" class="player-input" placeholder="Enter name" id="controllerPlayer1Name" value="Pac-Man">
                    </div>
                    <div class="player-card" onclick="selectControllerPlayer(2)">
                        <div class="player-emoji">🔴</div>
                        <div class="player-name">Player 2</div>
                        <input type="text" class="player-input" placeholder="Enter name" id="controllerPlayer2Name" value="Ms. Pac-Man">
                    </div>
                    <div class="player-card" onclick="selectControllerPlayer(3)">
                        <div class="player-emoji">🟢</div>
                        <div class="player-name">Player 3</div>
                        <input type="text" class="player-input" placeholder="Enter name" id="controllerPlayer3Name" value="Pac-Jr">
                    </div>
                </div>
            </div>

            <div class="difficulty-section">
                <div class="intro-section">
                    <h3>⚡ Level</h3>
                    <div class="difficulty-buttons">
                        <button class="difficulty-btn easy selected" onclick="selectControllerDifficulty('easy')">
                            🟢 EASY<br>15x15
                        </button>
                        <button class="difficulty-btn medium" onclick="selectControllerDifficulty('medium')">
                            🟡 MEDIUM<br>21x21
                        </button>
                        <button class="difficulty-btn hard" onclick="selectControllerDifficulty('hard')">
                            🔴 HARD<br>27x27
                        </button>
                        <button class="difficulty-btn expert" onclick="selectControllerDifficulty('expert')">
                            🟣 EXPERT<br>33x33
                        </button>
                    </div>
                </div>
            </div>

            <div class="difficulty-section">
                <div class="intro-section">
                    <h3>🗺️ Select Map</h3>
                    <div class="map-info">
                        <p>🗺️ Current: <span id="controllerCurrentMapName">Ultra-Complex Winding Maze</span></p>
                    </div>
                    <div class="difficulty-buttons">
                        <button class="difficulty-btn selected" onclick="selectControllerMap('map1')" id="controllerMap1Btn">
                            MAP 1<br><span id="controllerMap1Name">Ultra-Complex Winding Maze</span>
                        </button>
                        <button class="difficulty-btn" onclick="selectControllerMap('map2')" id="controllerMap2Btn">
                            MAP 2<br><span id="controllerMap2Name">Ultra-Complex Spiral Maze</span>
                        </button>
                    </div>
                </div>
            </div>

            <button class="start-btn" onclick="startControllerGame()">🎮 START CONTROLLER 🎮</button>
        </div>
    </div>

    <!-- Mobile Controller Game -->
    <div class="controller-slide" id="controllerGameSlide">
        <div class="controller-container">
            <h1 class="controller-title" id="controllerGameTitle">🟡 Pac-Man Controller</h1>
            
            <div class="timer-display" id="controllerTimerDisplay">
                <div class="timer-text">⏱️ Time: <span id="controllerGameTime">00:00</span></div>
            </div>

            <div class="coordinate-display">
                <div class="coordinate-text">Position: <span id="playerCoordinates">X: 1, Y: 1</span></div>
                <div class="coordinate-text">Goal: <span id="goalCoordinates">X: 13, Y: 13</span></div>
            </div>

            <div class="checkpoint-info">
                <h3 style="color: #ffff00; text-align: center; margin: 0 0 15px 0;">Colored Circles</h3>
                <div style="text-align: center; color: rgba(255, 255, 255, 0.9); font-size: 1rem;">
                    Collected: <span id="controllerComponentCount" style="color: #ffff00; font-weight: bold;">0/4</span>
                </div>
            </div>

            <div class="status-display">
                <div class="status-text" id="controllerStatus">Navigate to the goal coordinates!</div>
            </div>

            <div class="controls-container">
                <div class="dpad-container">
                    <button class="control-btn up" onclick="sendMove(0, -1)">↑</button>
                    <button class="control-btn left" onclick="sendMove(-1, 0)">←</button>
                    <button class="control-btn center">🎮</button>
                    <button class="control-btn right" onclick="sendMove(1, 0)">→</button>
                    <button class="control-btn down" onclick="sendMove(0, 1)">↓</button>
                </div>
            </div>

            <button class="reset-btn" onclick="backToControllerSetup()">🔙 Back to Setup</button>
        </div>
    </div>

    <!-- Victory Popup -->
    <div class="popup-overlay" id="victoryPopup">
        <div class="popup-modal">
            <div class="popup-emoji">🏆</div>
            <div class="popup-title">🏆 YOU ARE THE WINNER! 🏆</div>
            <div class="popup-message">All electronic components collected and goal reached!</div>
            <div class="popup-emoji">🕹️</div>
            <button class="popup-btn" onclick="closePopup()">Play Again</button>
            <button class="popup-btn" onclick="backToSetup()">New Arcade</button>
        </div>
    </div>

    <!-- Countdown Popup -->
    <div class="countdown-popup" id="countdownPopup">
        <div class="countdown-modal">
            <div class="countdown-message">⚡ GET READY! ⚡</div>
            <div class="countdown-number" id="countdownNumber">3</div>
            <div class="countdown-message">🕹️ mazElectro STARTING! 🕹️</div>
        </div>
    </div>

    <!-- Freeze Popup -->
    <div class="freeze-popup" id="freezePopup">
        <div class="freeze-modal" id="freezeModal">
            <div class="freeze-title" id="freezeTitle">RED CARD</div>
            <div class="freeze-message">⚡ CHECKPOINT PENALTY ⚡</div>
            <div class="freeze-timer" id="freezeTimer">5</div>
            <div class="freeze-message">Player Frozen!</div>
        </div>
    </div>

    <!-- Fullscreen Maze Overlay -->
    <div class="fullscreen-overlay" id="fullscreenOverlay">
        <div class="fullscreen-controls">
            <button class="fullscreen-btn" onclick="exitFullscreen()">❌ EXIT FULLSCREEN</button>
        </div>
        <div class="fullscreen-maze-container">
            <div class="fullscreen-maze" id="fullscreenMaze">
                <!-- Fullscreen maze cells will be generated here -->
            </div>
        </div>
    </div>

    <script>
        // Game state
        let MAZE_SIZE = 15;
        let maze = [];
        let playerPos = { x: 1, y: 1 };
        let goalPos = { x: 13, y: 13 };
        let checkpoints = [];
        let collectedCheckpoints = [];
        let gameWon = false;
        let selectedPlayer = 1;
        let selectedDifficulty = 'easy';
        let selectedMap = 'map1';
        let playerColors = ['🟡', '🔴', '🟢'];
        let playerNames = ['Pac-Man', 'Ms. Pac-Man', 'Pac-Jr'];
        
        // Blinking maze system for Map 2
        let isBlinkingMode = false;
        let mazeVisible = true;
        let blinkTimer = null;
        
        // Freeze system
        let isFrozen = false;
        let freezeTimer = null;
        let cardMessages = ['GREEN CARD', 'YELLOW CARD', 'RED CARD'];
        let usedCards = [];

        // Timer system
        let gameTimer = null;
        let startTime = null;
        let gameStarted = false;

        // Controller state
        let controllerSelectedPlayer = 1;
        let controllerSelectedDifficulty = 'easy';
        let controllerSelectedMap = 'map1';
        let isController = false;

        // Check if this is a controller instance
        const urlParams = new URLSearchParams(window.location.search);
        if (urlParams.get('controller') === 'true') {
            isController = true;
            // Show controller interface
            document.querySelectorAll('.slide').forEach(slide => {
                slide.classList.remove('active');
                slide.style.display = 'none';
            });
            document.querySelectorAll('.controller-slide').forEach(slide => slide.style.display = 'none');
            document.getElementById('controllerSetupSlide').classList.add('active');
            document.getElementById('controllerSetupSlide').style.display = 'block';
        }

        // ULTRA-COMPLEX MAZE LAYOUTS - Maximum wall density with intricate pathways
        const mazeLayouts = {
            easy: {
                map1: [
                    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
                    [1,0,1,0,1,0,1,0,1,0,1,0,1,0,1],
                    [1,0,1,0,1,0,1,0,1,0,1,0,1,0,1],
                    [1,0,0,0,1,1,1,0,1,1,1,0,0,0,1],
                    [1,1,1,0,1,0,0,0,0,0,1,0,1,1,1],
                    [1,0,0,0,1,0,1,1,1,0,1,0,0,0,1],
                    [1,0,1,1,1,0,1,0,1,0,1,1,1,0,1],
                    [1,0,1,0,0,0,1,0,1,0,0,0,1,0,1],
                    [1,0,1,0,1,1,1,0,1,1,1,0,1,0,1],
                    [1,0,0,0,1,0,0,0,0,0,1,0,0,0,1],
                    [1,1,1,0,1,0,1,1,1,0,1,0,1,1,1],
                    [1,0,0,0,1,0,1,0,1,0,1,0,0,0,1],
                    [1,0,1,1,1,0,1,0,1,0,1,1,1,0,1],
                    [1,0,0,0,0,0,0,0,1,0,0,0,0,0,1],
                    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
                ],
                map2: [
                    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
                    [1,0,1,0,1,0,1,0,1,0,1,0,1,0,1],
                    [1,0,1,0,1,0,1,0,1,0,1,0,1,0,1],
                    [1,0,0,0,1,1,1,0,1,1,1,0,0,0,1],
                    [1,1,1,0,1,0,0,0,0,0,1,0,1,1,1],
                    [1,0,0,0,1,0,1,1,1,0,1,0,0,0,1],
                    [1,0,1,1,1,0,1,0,1,0,1,1,1,0,1],
                    [1,0,1,0,0,0,0,0,1,0,0,0,1,0,1],
                    [1,0,1,0,1,1,1,0,1,1,1,0,1,0,1],
                    [1,0,0,0,1,0,0,0,0,0,1,0,0,0,1],
                    [1,1,1,0,1,0,1,1,1,0,1,0,1,1,1],
                    [1,0,0,0,1,0,1,0,0,0,1,0,0,0,1],
                    [1,0,1,1,1,0,1,0,1,1,1,1,1,0,1],
                    [1,0,0,0,0,0,0,0,1,0,0,0,0,0,1],
                    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
                ]
            },
            medium: {
                map1: generateUltraComplexMaze(21, 'network'),
                map2: generateUltraComplexMaze(21, 'junction')
            },
            hard: {
                map1: generateUltraComplexMaze(27, 'complex'),
                map2: generateUltraComplexMaze(27, 'ultimate')
            },
            expert: {
                map1: generateUltraComplexMaze(33, 'ultimate'),
                map2: generateUltraComplexMaze(33, 'nightmare')
            }
        };

        // ULTRA-COMPLEX MAZE GENERATION - Creates maximum density mazes with intricate pathways
        function generateUltraComplexMaze(size, pattern) {
            const maze = Array(size).fill().map(() => Array(size).fill(1));
            
            // Generate ultra-complex maze using modified recursive backtracking
            const visited = Array(size).fill().map(() => Array(size).fill(false));
            const stack = [];
            
            let currentX = 1, currentY = 1;
            maze[currentY][currentX] = 0;
            visited[currentY][currentX] = true;
            stack.push([currentX, currentY]);
            
            while (stack.length > 0) {
                const neighbors = [];
                const directions = [[0, -2], [2, 0], [0, 2], [-2, 0]];
                
                for (const [dx, dy] of directions) {
                    const newX = currentX + dx;
                    const newY = currentY + dy;
                    
                    if (newX > 0 && newX < size - 1 && newY > 0 && newY < size - 1 && !visited[newY][newX]) {
                        neighbors.push([newX, newY, dx, dy]);
                    }
                }
                
                if (neighbors.length > 0) {
                    const [nextX, nextY, dx, dy] = neighbors[Math.floor(Math.random() * neighbors.length)];
                    
                    maze[currentY + dy/2][currentX + dx/2] = 0;
                    maze[nextY][nextX] = 0;
                    visited[nextY][nextX] = true;
                    
                    stack.push([currentX, currentY]);
                    currentX = nextX;
                    currentY = nextY;
                } else {
                    [currentX, currentY] = stack.pop();
                }
            }
            
            // Ensure start and goal are accessible
            maze[1][1] = 0;
            maze[1][2] = 0;
            maze[2][1] = 0;
            
            maze[size-2][size-2] = 0;
            maze[size-2][size-3] = 0;
            maze[size-3][size-2] = 0;
            
            return maze;
        }

        // Difficulty settings with ultra-complex maze challenges
        const difficulties = {
            easy: { 
                size: 15, 
                cellSize: 25,
                maps: {
                    map1: {
                        name: "Ultra-Complex Winding Maze",
                        start: { x: 1, y: 1 },
                        goal: { x: 13, y: 13 },
                        checkpoints: [
                            { x: 1, y: 13, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 13, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 7, y: 7, card: 'yellow', difficulty: 'medium' },   // Center (far from corners)
                            { x: 3, y: 9, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 11, y: 5, card: 'red', difficulty: 'hard' }  // Far from other checkpoints
                        ]
                    },
                    map2: {
                        name: "Ultra-Complex Spiral Maze",
                        start: { x: 1, y: 1 },
                        goal: { x: 13, y: 13 },
                        checkpoints: [
                            { x: 1, y: 13, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 13, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 7, y: 7, card: 'yellow', difficulty: 'medium' },   // Center
                            { x: 3, y: 9, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 11, y: 5, card: 'red', difficulty: 'hard' }  // Far from other checkpoints
                        ]
                    }
                }
            },
            medium: { 
                size: 21, 
                cellSize: 20,
                maps: {
                    map1: {
                        name: "Extreme Network Maze",
                        start: { x: 1, y: 1 },
                        goal: { x: 19, y: 19 },
                        checkpoints: [
                            { x: 1, y: 19, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 19, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 19, y: 19, card: 'yellow', difficulty: 'medium' }, // Bottom-right corner (goal area)
                            { x: 10, y: 10, card: 'yellow', difficulty: 'medium' }, // Center
                            { x: 5, y: 15, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 15, y: 5, card: 'red', difficulty: 'hard' },       // Far from other checkpoints
                            { x: 7, y: 3, card: 'red', difficulty: 'hard' }      // Far from other checkpoints
                        ]
                    },
                    map2: {
                        name: "Extreme Junction Complex",
                        start: { x: 1, y: 1 },
                        goal: { x: 19, y: 19 },
                        checkpoints: [
                            { x: 1, y: 19, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 19, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 7, y: 7, card: 'yellow', difficulty: 'medium' },   // Far from corners
                            { x: 13, y: 13, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 9, y: 17, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 3, y: 17, card: 'red', difficulty: 'hard' },       // Far from other checkpoints
                            { x: 17, y: 3, card: 'red', difficulty: 'hard' }     // Far from other checkpoints
                        ]
                    }
                }
            },
            hard: { 
                size: 27, 
                cellSize: 16,
                maps: {
                    map1: {
                        name: "Insane Arcade Network",
                        start: { x: 1, y: 1 },
                        goal: { x: 25, y: 25 },
                        checkpoints: [
                            { x: 1, y: 25, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 25, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 25, y: 25, card: 'green', difficulty: 'easy' },   // Bottom-right corner (goal area)
                            { x: 1, y: 1, card: 'yellow', difficulty: 'medium' },   // Top-left corner (start area)
                            { x: 13, y: 13, card: 'yellow', difficulty: 'medium' }, // Center
                            { x: 7, y: 19, card: 'yellow', difficulty: 'medium' },      // Far from corners
                            { x: 19, y: 7, card: 'red', difficulty: 'hard' },   // Far from corners
                            { x: 5, y: 5, card: 'red', difficulty: 'hard' },  // Far from other checkpoints
                            { x: 21, y: 21, card: 'red', difficulty: 'hard' }  // Far from other checkpoints
                        ]
                    },
                    map2: {
                        name: "Insane Branching Paths",
                        start: { x: 1, y: 1 },
                        goal: { x: 25, y: 25 },
                        checkpoints: [
                            { x: 1, y: 25, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 25, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 25, y: 25, card: 'green', difficulty: 'easy' },   // Bottom-right corner (goal area)
                            { x: 9, y: 17, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 17, y: 9, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 13, y: 13, card: 'yellow', difficulty: 'medium' },      // Center
                            { x: 21, y: 21, card: 'red', difficulty: 'hard' },  // Far from corners
                            { x: 5, y: 13, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 13, y: 5, card: 'red', difficulty: 'hard' }  // Far from other checkpoints
                        ]
                    }
                }
            },
            expert: { 
                size: 33, 
                cellSize: 12,
                maps: {
                    map1: {
                        name: "Nightmare Arcade Maze",
                        start: { x: 1, y: 1 },
                        goal: { x: 31, y: 31 },
                        checkpoints: [
                            { x: 1, y: 31, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 31, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 31, y: 31, card: 'green', difficulty: 'easy' },   // Bottom-right corner (goal area)
                            { x: 1, y: 1, card: 'green', difficulty: 'easy' },   // Top-left corner (start area)
                            { x: 31, y: 15, card: 'green', difficulty: 'easy' }, // Right edge, far from corners
                            { x: 16, y: 16, card: 'yellow', difficulty: 'medium' },     // Center
                            { x: 7, y: 25, card: 'yellow', difficulty: 'medium' },   // Far from corners
                            { x: 25, y: 7, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 11, y: 11, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 21, y: 21, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 5, y: 5, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 27, y: 27, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 9, y: 19, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 19, y: 9, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 15, y: 25, card: 'red', difficulty: 'hard' } // Far from other checkpoints
                        ]
                    },
                    map2: {
                        name: "Nightmare Network Hell",
                        start: { x: 1, y: 1 },
                        goal: { x: 31, y: 31 },
                        checkpoints: [
                            { x: 1, y: 31, card: 'green', difficulty: 'easy' },      // Bottom-left corner
                            { x: 31, y: 1, card: 'green', difficulty: 'easy' },    // Top-right corner
                            { x: 31, y: 31, card: 'green', difficulty: 'easy' },   // Bottom-right corner (goal area)
                            { x: 1, y: 1, card: 'green', difficulty: 'easy' },   // Top-left corner (start area)
                            { x: 1, y: 15, card: 'green', difficulty: 'easy' }, // Left edge, far from corners
                            { x: 15, y: 1, card: 'yellow', difficulty: 'medium' },      // Top edge, far from corners
                            { x: 9, y: 23, card: 'yellow', difficulty: 'medium' },   // Far from corners
                            { x: 23, y: 9, card: 'yellow', difficulty: 'medium' }, // Far from corners
                            { x: 13, y: 19, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 19, y: 13, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 7, y: 7, card: 'yellow', difficulty: 'medium' }, // Far from other checkpoints
                            { x: 25, y: 25, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 11, y: 27, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 27, y: 11, card: 'red', difficulty: 'hard' }, // Far from other checkpoints
                            { x: 17, y: 17, card: 'red', difficulty: 'hard' } // Far from other checkpoints
                        ]
                    }
                }
            }
        };

        // Main game functions
        function selectPlayer(playerNum) {
            document.querySelectorAll('#setupSlide .player-card').forEach(card => {
                card.classList.remove('selected');
            });
            
            selectedPlayer = playerNum;
            document.querySelectorAll('#setupSlide .player-card')[playerNum - 1].classList.add('selected');
            
            const nameInput = document.getElementById(`player${playerNum}Name`);
            playerNames[playerNum - 1] = nameInput.value || playerNames[playerNum - 1];
        }

        function selectDifficulty(difficulty) {
            document.querySelectorAll('#setupSlide .difficulty-section .difficulty-btn').forEach(btn => {
                btn.classList.remove('selected');
            });
            
            selectedDifficulty = difficulty;
            document.querySelector(`#setupSlide .difficulty-section .difficulty-btn.${difficulty}`).classList.add('selected');
            
            MAZE_SIZE = difficulties[difficulty].size;
            selectedMap = 'map1';
            const currentMap = difficulties[difficulty].maps[selectedMap];
            playerPos = { ...currentMap.start };
            goalPos = { ...currentMap.goal };
            
            const difficultyMaps = difficulties[difficulty].maps;
            document.getElementById('map1Name').textContent = difficultyMaps.map1.name;
            document.getElementById('map2Name').textContent = difficultyMaps.map2.name;
            document.getElementById('currentMapName').textContent = difficultyMaps.map1.name;
            
            document.querySelectorAll('#setupSlide .map-info + .difficulty-buttons .difficulty-btn').forEach(btn => {
                btn.classList.remove('selected');
            });
            document.getElementById('map1Btn').classList.add('selected');
        }

        function selectMap(mapKey) {
            selectedMap = mapKey;
            
            document.querySelectorAll('#setupSlide .map-info + .difficulty-buttons .difficulty-btn').forEach(btn => {
                btn.classList.remove('selected');
            });
            document.getElementById(`${mapKey}Btn`).classList.add('selected');
            
            const currentMap = difficulties[selectedDifficulty].maps[mapKey];
            document.getElementById('currentMapName').textContent = currentMap.name;
            
            loadFixedMap();
        }

        function startBlinkingMaze() {
            if (selectedMap !== 'map2') return;
            
            isBlinkingMode = true;
            mazeVisible = true;
            
            // Start the continuous blinking cycle
            function blinkCycle() {
                if (!isBlinkingMode || gameWon) return;
                
                // Show maze for 5 seconds
                showMaze();
                mazeVisible = true;
                
                setTimeout(() => {
                    if (!isBlinkingMode || gameWon) return;
                    
                    // Hide maze for 10 seconds
                    hideMaze();
                    mazeVisible = false;
                    
                    setTimeout(() => {
                        if (!isBlinkingMode || gameWon) return;
                        
                        // Start the cycle again
                        blinkCycle();
                    }, 10000); // 10 seconds hidden
                }, 5000); // 5 seconds visible
            }
            
            // Start the first cycle
            blinkCycle();
        }

        function stopBlinkingMaze() {
            isBlinkingMode = false;
            mazeVisible = true;
            
            if (blinkTimer) {
                clearInterval(blinkTimer);
                blinkTimer = null;
            }
            
            // Ensure maze is visible when stopping
            showMaze();
        }

        function hideMaze() {
            if (isController) return;
            
            const mazeElement = document.getElementById('maze');
            const fullscreenMazeElement = document.getElementById('fullscreenMaze');
            
            // Hide ALL cells except goal and player
            const cells = mazeElement.querySelectorAll('.cell');
            cells.forEach((cell, index) => {
                const x = index % MAZE_SIZE;
                const y = Math.floor(index / MAZE_SIZE);
                
                // Keep goal and player visible during blackout
                if ((x === goalPos.x && y === goalPos.y) || (x === playerPos.x && y === playerPos.y)) {
                    cell.style.opacity = '1';
                } else {
                    cell.style.opacity = '0';
                }
            });
            
            // Also hide fullscreen maze if visible
            const fullscreenOverlay = document.getElementById('fullscreenOverlay');
            if (fullscreenOverlay && fullscreenOverlay.classList.contains('show')) {
                const fullscreenCells = fullscreenMazeElement.querySelectorAll('.cell');
                fullscreenCells.forEach((cell, index) => {
                    const x = index % MAZE_SIZE;
                    const y = Math.floor(index / MAZE_SIZE);
                    
                    // Keep goal and player visible during blackout
                    if ((x === goalPos.x && y === goalPos.y) || (x === playerPos.x && y === playerPos.y)) {
                        cell.style.opacity = '1';
                    } else {
                        cell.style.opacity = '0';
                    }
                });
            }
        }

        function showMaze() {
            if (isController) return;
            
            const mazeElement = document.getElementById('maze');
            const fullscreenMazeElement = document.getElementById('fullscreenMaze');
            
            // Show all cells
            const cells = mazeElement.querySelectorAll('.cell');
            cells.forEach(cell => {
                cell.style.opacity = '1';
            });
            
            // Also show fullscreen maze if visible
            const fullscreenOverlay = document.getElementById('fullscreenOverlay');
            if (fullscreenOverlay && fullscreenOverlay.classList.contains('show')) {
                const fullscreenCells = fullscreenMazeElement.querySelectorAll('.cell');
                fullscreenCells.forEach(cell => {
                    cell.style.opacity = '1';
                });
            }
        }

        // Controller functions
        function selectControllerPlayer(playerNum) {
            document.querySelectorAll('#controllerSetupSlide .player-card').forEach(card => {
                card.classList.remove('selected');
            });
            
            controllerSelectedPlayer = playerNum;
            document.querySelectorAll('#controllerSetupSlide .player-card')[playerNum - 1].classList.add('selected');
            
            const nameInput = document.getElementById(`controllerPlayer${playerNum}Name`);
            playerNames[playerNum - 1] = nameInput.value || playerNames[playerNum - 1];
        }

        function selectControllerDifficulty(difficulty) {
            document.querySelectorAll('#controllerSetupSlide .difficulty-section .difficulty-btn').forEach(btn => {
                btn.classList.remove('selected');
            });
            
            controllerSelectedDifficulty = difficulty;
            document.querySelector(`#controllerSetupSlide .difficulty-section .difficulty-btn.${difficulty}`).classList.add('selected');
            
            const difficultyMaps = difficulties[difficulty].maps;
            document.getElementById('controllerMap1Name').textContent = difficultyMaps.map1.name;
            document.getElementById('controllerMap2Name').textContent = difficultyMaps.map2.name;
            document.getElementById('controllerCurrentMapName').textContent = difficultyMaps.map1.name;
            
            document.querySelectorAll('#controllerSetupSlide .map-info + .difficulty-buttons .difficulty-btn').forEach(btn => {
                btn.classList.remove('selected');
            });
            document.getElementById('controllerMap1Btn').classList.add('selected');
            controllerSelectedMap = 'map1';
        }

        function selectControllerMap(mapKey) {
            controllerSelectedMap = mapKey;
            
            document.querySelectorAll('#controllerSetupSlide .map-info + .difficulty-buttons .difficulty-btn').forEach(btn => {
                btn.classList.remove('selected');
            });
            document.getElementById(`controller${mapKey.charAt(0).toUpperCase() + mapKey.slice(1)}Btn`).classList.add('selected');
            
            const currentMap = difficulties[controllerSelectedDifficulty].maps[mapKey];
            document.getElementById('controllerCurrentMapName').textContent = currentMap.name;
        }

        function startControllerGame() {
            const nameInput = document.getElementById(`controllerPlayer${controllerSelectedPlayer}Name`);
            playerNames[controllerSelectedPlayer - 1] = nameInput.value || playerNames[controllerSelectedPlayer - 1];
            
            // Set up controller game state
            selectedPlayer = controllerSelectedPlayer;
            selectedDifficulty = controllerSelectedDifficulty;
            selectedMap = controllerSelectedMap;
            
            // Hide setup slide and show controller game slide
            document.getElementById('controllerSetupSlide').classList.remove('active');
            document.getElementById('controllerSetupSlide').style.display = 'none';
            document.getElementById('controllerGameSlide').classList.add('active');
            document.getElementById('controllerGameSlide').style.display = 'block';
            
            document.getElementById('controllerGameTitle').textContent = `${playerColors[selectedPlayer - 1]} ${playerNames[selectedPlayer - 1]} Controller`;
            
            resetControllerGame();
            startCountdown();
        }

        function resetControllerGame() {
            gameWon = false;
            isFrozen = false;
            gameStarted = false;
            usedCards = [];
            
            stopGameTimer();
            stopBlinkingMaze();
            
            if (freezeTimer) {
                clearInterval(freezeTimer);
                freezeTimer = null;
            }
            
            document.getElementById('freezePopup').classList.remove('show');
            document.getElementById('countdownPopup').classList.remove('show');
            
            loadFixedMap();
            updateControllerDisplay();
        }

        function updateControllerDisplay() {
            // Update coordinates
            document.getElementById('playerCoordinates').textContent = `X: ${playerPos.x}, Y: ${playerPos.y}`;
            document.getElementById('goalCoordinates').textContent = `X: ${goalPos.x}, Y: ${goalPos.y}`;
            
            // Update component count
            const componentCountElement = document.getElementById('controllerComponentCount');
            if (componentCountElement) {
                componentCountElement.textContent = `${collectedCheckpoints.length}/${checkpoints.length}`;
            }
            
            // Update status
            const statusElement = document.getElementById('controllerStatus');
            if (gameWon) {
                statusElement.textContent = `🏆 Victory! All components collected! 🏆`;
            } else if (collectedCheckpoints.length === checkpoints.length) {
                statusElement.textContent = `⚡ All circles collected! Head to goal! ⚡`;
            } else {
                statusElement.textContent = `Explore and find colored circles!`;
            }
        }

        function sendMove(dx, dy) {
            // Simulate movement for controller
            movePlayer(dx, dy);
            updateControllerDisplay();
        }

        function backToControllerSetup() {
            document.getElementById('controllerGameSlide').classList.remove('active');
            document.getElementById('controllerGameSlide').style.display = 'none';
            document.getElementById('controllerSetupSlide').classList.add('active');
            document.getElementById('controllerSetupSlide').style.display = 'block';
        }

        function startGame() {
            const nameInput = document.getElementById(`player${selectedPlayer}Name`);
            playerNames[selectedPlayer - 1] = nameInput.value || playerNames[selectedPlayer - 1];
            
            document.getElementById('setupSlide').classList.remove('active');
            document.getElementById('gameSlide').classList.add('active');
            
            document.getElementById('gameTitle').textContent = `${playerColors[selectedPlayer - 1]}${playerNames[selectedPlayer - 1]} - mazElectro${playerColors[selectedPlayer - 1]}`;
            
            resetGame();
            startCountdown();
        }

        function showSetupSlide() {
            document.getElementById('mainMenuSlide').classList.remove('active');
            document.getElementById('setupSlide').classList.add('active');
        }

        function showControllerSetup() {
            document.getElementById('mainMenuSlide').classList.remove('active');
            document.getElementById('controllerSetupDesktopSlide').classList.add('active');
            generateQR();
        }

        function backToMainMenu() {
            // Hide all slides
            document.querySelectorAll('.slide').forEach(slide => {
                slide.classList.remove('active');
            });
            // Show main menu
            document.getElementById('mainMenuSlide').classList.add('active');
            document.getElementById('victoryPopup').classList.remove('show');
        }

        function backToSetup() {
            if (isController) {
                document.getElementById('controllerGameSlide').classList.remove('active');
                document.getElementById('controllerSetupSlide').classList.add('active');
            } else {
                document.getElementById('gameSlide').classList.remove('active');
                document.getElementById('setupSlide').classList.add('active');
            }
            document.getElementById('victoryPopup').classList.remove('show');
        }

        function startCountdown() {
            gameStarted = false;
            isFrozen = true; // Prevent movement during countdown
            
            const countdownPopup = document.getElementById('countdownPopup');
            const countdownNumber = document.getElementById('countdownNumber');
            
            countdownPopup.classList.add('show');
            
            let count = 3;
            countdownNumber.textContent = count;
            
            const countdownInterval = setInterval(() => {
                count--;
                if (count > 0) {
                    countdownNumber.textContent = count;
                    // Re-trigger animation
                    countdownNumber.style.animation = 'none';
                    setTimeout(() => {
                        countdownNumber.style.animation = 'countdownPulse 1s ease-in-out';
                    }, 10);
                } else {
                    countdownNumber.textContent = 'GO!';
                    countdownNumber.style.animation = 'none';
                    setTimeout(() => {
                        countdownNumber.style.animation = 'countdownPulse 1s ease-in-out';
                    }, 10);
                    
                    setTimeout(() => {
                        countdownPopup.classList.remove('show');
                        startGameTimer();
                        isFrozen = false; // Allow movement
                        gameStarted = true;
                        
                        // Start blinking maze if Map 2 is selected
                        if (selectedMap === 'map2') {
                            startBlinkingMaze();
                        }
                    }, 1000);
                    
                    clearInterval(countdownInterval);
                }
            }, 1000);
        }

        function startGameTimer() {
            startTime = Date.now();
            gameTimer = setInterval(updateGameTimer, 100);
        }

        function updateGameTimer() {
            if (!gameStarted || gameWon) return;
            
            const elapsed = Date.now() - startTime;
            const minutes = Math.floor(elapsed / 60000);
            const seconds = Math.floor((elapsed % 60000) / 1000);
            const milliseconds = Math.floor((elapsed % 1000) / 10);
            
            const timeString = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}.${milliseconds.toString().padStart(2, '0')}`;
            
            // Only update timer on controller device (not main game screen)
            if (isController) {
                const controllerGameTimeElement = document.getElementById('controllerGameTime');
                if (controllerGameTimeElement) {
                    controllerGameTimeElement.textContent = timeString;
                }
            }
        }

        function stopGameTimer() {
            if (gameTimer) {
                clearInterval(gameTimer);
                gameTimer = null;
            }
        }

        function resetGame() {
            gameWon = false;
            isFrozen = false;
            gameStarted = false;
            usedCards = [];
            
            stopGameTimer();
            stopBlinkingMaze();
            
            if (freezeTimer) {
                clearInterval(freezeTimer);
                freezeTimer = null;
            }
            
            document.getElementById('freezePopup').classList.remove('show');
            document.getElementById('countdownPopup').classList.remove('show');
            
            // Reset timer display on controller
            if (isController) {
                const controllerGameTimeElement = document.getElementById('controllerGameTime');
                if (controllerGameTimeElement) {
                    controllerGameTimeElement.textContent = '00:00.00';
                }
            }
            
            loadFixedMap();
            renderMaze();
            updateStatus();
        }

        function loadFixedMap() {
            const currentMap = difficulties[selectedDifficulty].maps[selectedMap];
            
            const mazeLayout = mazeLayouts[selectedDifficulty][selectedMap];
            maze = mazeLayout.map(row => [...row]);
            
            playerPos = { ...currentMap.start };
            goalPos = { ...currentMap.goal };
            checkpoints = [...currentMap.checkpoints];
            collectedCheckpoints = [];
            
            updateCheckpointDisplay();
        }

        function renderMaze() {
            if (isController) return; // Don't render maze on controller
            
            const mazeElement = document.getElementById('maze');
            const cellSize = difficulties[selectedDifficulty].cellSize;
            
            mazeElement.style.gridTemplateColumns = `repeat(${MAZE_SIZE}, ${cellSize}px)`;
            mazeElement.style.gridTemplateRows = `repeat(${MAZE_SIZE}, ${cellSize}px)`;
            mazeElement.innerHTML = '';
            
            for (let y = 0; y < MAZE_SIZE; y++) {
                for (let x = 0; x < MAZE_SIZE; x++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.style.width = `${cellSize}px`;
                    cell.style.height = `${cellSize}px`;
                    cell.style.fontSize = `${Math.max(8, cellSize - 4)}px`;
                    
                    if (x === playerPos.x && y === playerPos.y) {
                        cell.className += ' player';
                        cell.textContent = playerColors[selectedPlayer - 1];
                    } else if (x === goalPos.x && y === goalPos.y) {
                        cell.className += ' goal';
                        cell.textContent = '🎯';
                    } else if (maze[y][x] === 1) {
                        cell.className += ' wall';
                    } else {
                        // Check if this is a checkpoint location
                        const checkpoint = checkpoints.find(cp => cp.x === x && cp.y === y);
                        const isCollected = collectedCheckpoints.some(cp => cp.x === x && cp.y === y);
                        
                        if (checkpoint && !isCollected) {
                            cell.className += ` checkpoint ${checkpoint.card}`;
                            cell.innerHTML = `<span style="font-size: 1.2em;">●</span>`;
                        } else {
                            cell.className += ' path';
                        }
                    }
                    
                    mazeElement.appendChild(cell);
                }
            }
        }

        function movePlayer(dx, dy) {
            // Don't allow movement if frozen or game hasn't started
            if (isFrozen || !gameStarted) {
                return;
            }
            
            let newX = playerPos.x + dx;
            let newY = playerPos.y + dy;
            
            if (newX < 0 || newX >= MAZE_SIZE || newY < 0 || newY >= MAZE_SIZE) {
                return;
            }
            
            if (maze[newY] && maze[newY][newX] === 0) {
                playerPos.x = newX;
                playerPos.y = newY;
                
                // Check for checkpoint collection
                const checkpoint = checkpoints.find(cp => cp.x === newX && cp.y === newY);
                if (checkpoint && !collectedCheckpoints.some(cp => cp.x === newX && cp.y === newY)) {
                    collectedCheckpoints.push(checkpoint);
                    updateCheckpointDisplay();
                    
                    // Trigger freeze penalty
                    triggerFreezePenalty();
                }
                
                // Check for victory (must collect all checkpoints first)
                if (newX === goalPos.x && newY === goalPos.y) {
                    if (collectedCheckpoints.length === checkpoints.length) {
                        gameWon = true;
                        stopGameTimer();
                        stopBlinkingMaze(); // Stop blinking immediately when goal is reached
                        showVictoryPopup();
                    }
                }
                
                if (!isController) {
                    renderMaze();
                    updateStatus();
                    
                    // If maze is in blinking mode and currently hidden, keep it hidden even after movement
                    if (isBlinkingMode && !mazeVisible) {
                        hideMaze();
                    }
                }
            }
        }

        function triggerFreezePenalty() {
            // Get the last collected checkpoint to determine card type
            const lastCheckpoint = collectedCheckpoints[collectedCheckpoints.length - 1];
            
            // Determine card type based on the checkpoint's card property
            let cardMessage;
            let cardClass;
            
            if (lastCheckpoint.card === 'green') {
                cardMessage = 'GREEN CARD';
                cardClass = 'green';
            } else if (lastCheckpoint.card === 'yellow') {
                cardMessage = 'YELLOW CARD';
                cardClass = 'yellow';
            } else if (lastCheckpoint.card === 'red') {
                cardMessage = 'RED CARD';
                cardClass = ''; // default red styling
            }
            
            showFreezePopup(cardMessage, cardClass);
        }

        function getCheckpointCounts() {
            // Return checkpoint counts based on difficulty level
            switch(selectedDifficulty) {
                case 'easy':
                    return { easy: 2, medium: 2, hard: 1, total: 5 };
                case 'medium':
                    return { easy: 2, medium: 3, hard: 2, total: 7 };
                case 'hard':
                    return { easy: 3, medium: 3, hard: 3, total: 9 };
                case 'expert':
                    return { easy: 5, medium: 6, hard: 4, total: 15 };
                default:
                    return { easy: 2, medium: 2, hard: 1, total: 5 };
            }
        }

        function showFreezePopup(cardMessage, cardClass) {
            isFrozen = true;
            
            const freezePopup = document.getElementById('freezePopup');
            const freezeModal = document.getElementById('freezeModal');
            const freezeTitle = document.getElementById('freezeTitle');
            const freezeTimer = document.getElementById('freezeTimer');
            
            // Set card message and styling
            freezeTitle.textContent = cardMessage;
            freezeModal.className = 'freeze-modal ' + cardClass;
            
            // Show popup
            freezePopup.classList.add('show');
            
            // Start countdown
            let timeLeft = 5;
            freezeTimer.textContent = timeLeft;
            
            const countdown = setInterval(() => {
                timeLeft--;
                freezeTimer.textContent = timeLeft;
                
                if (timeLeft <= 0) {
                    clearInterval(countdown);
                    hideFreezePopup();
                }
            }, 1000);
            
            freezeTimer = countdown;
        }

        function hideFreezePopup() {
            const freezePopup = document.getElementById('freezePopup');
            freezePopup.classList.remove('show');
            isFrozen = false;
            
            if (freezeTimer) {
                clearInterval(freezeTimer);
                freezeTimer = null;
            }
        }

        function updateStatus() {
            if (isController) return;
            
            const statusElement = document.getElementById('status');
            if (gameWon) {
                statusElement.textContent = `🏆 ${playerNames[selectedPlayer - 1]} wins! All circles collected! 🏆`;
                statusElement.className = 'status success';
            } else if (collectedCheckpoints.length === checkpoints.length) {
                statusElement.textContent = `⚡ All circles collected! Head to the goal! ⚡`;
                statusElement.className = 'status success';
            } else {
                statusElement.textContent = `${playerNames[selectedPlayer - 1]}, collect colored circles and reach the goal!`;
                statusElement.className = 'status';
            }
        }

        function updateCheckpointDisplay() {
            // This function is now simplified since controller doesn't show checkpoint details
        }



        function showVictoryPopup() {
            // Stop blinking maze when game is won
            stopBlinkingMaze();
            
            // Calculate final time
            const elapsed = Date.now() - startTime;
            const minutes = Math.floor(elapsed / 60000);
            const seconds = Math.floor((elapsed % 60000) / 1000);
            const milliseconds = Math.floor((elapsed % 1000) / 10);
            const finalTime = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}.${milliseconds.toString().padStart(2, '0')}`;
            
            // Update victory popup with completion time
            const victoryPopup = document.getElementById('victoryPopup');
            const popupMessage = victoryPopup.querySelector('.popup-message');
            popupMessage.innerHTML = `🏆 YOU ARE THE WINNER! 🏆<br><br>⏱️ Completion Time: <strong>${finalTime}</strong><br><br>All electronic components collected and goal reached!`;
            
            // Show victory popup immediately
            victoryPopup.classList.add('show');
        }



        function closePopup() {
            document.getElementById('victoryPopup').classList.remove('show');
            if (isController) {
                resetControllerGame();
            } else {
                resetGame();
            }
        }



        function generateQR() {
            const qrElement = document.getElementById('qrCode');
            
            const gameRoom = sessionStorage.getItem('gameRoom') || Math.random().toString(36).substr(2, 9);
            sessionStorage.setItem('gameRoom', gameRoom);
            
            // Create a simple URL that opens the controller page
            const controllerUrl = window.location.href.split('?')[0] + '?controller=true&room=' + gameRoom;
            
            // Generate actual QR code using QR Server API
            const qrCodeUrl = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(controllerUrl)}`;
            
            qrElement.innerHTML = `
                <img src="${qrCodeUrl}" alt="QR Code for Mobile Controller" style="width: 200px; height: 200px; border-radius: 15px;" onerror="this.style.display='none'; this.nextElementSibling.style.display='block';">
                <div style="width: 200px; height: 200px; background: white; display: none; flex-direction: column; align-items: center; justify-content: center; font-size: 0.9rem; text-align: center; color: black; border-radius: 15px; padding: 15px; box-sizing: border-box;">
                    <div style="font-size: 3rem; margin-bottom: 10px;">📱</div>
                    <div style="font-weight: bold; margin-bottom: 6px;">mazElectro</div>
                    <div style="margin-bottom: 6px; color: #333;">Mobile Controller</div>
                    <div style="font-size: 0.8rem; background: #f0f0f0; padding: 6px; border-radius: 6px; margin: 6px 0;">Room: ${gameRoom}</div>
                    <div style="font-size: 0.7rem; margin-top: 6px; color: #666;">Scan to connect</div>
                </div>
            `;
            
            document.getElementById('controllerCount').textContent = Math.floor(Math.random() * 3) + 1;
        }

        function copyToClipboard(text) {
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text).then(() => {
                    showCopySuccess();
                }).catch(() => {
                    fallbackCopyTextToClipboard(text);
                });
            } else {
                fallbackCopyTextToClipboard(text);
            }
        }

        function fallbackCopyTextToClipboard(text) {
            const textArea = document.createElement("textarea");
            textArea.value = text;
            textArea.style.position = "fixed";
            textArea.style.left = "-999999px";
            textArea.style.top = "-999999px";
            document.body.appendChild(textArea);
            textArea.focus();
            textArea.select();
            
            try {
                document.execCommand('copy');
                showCopySuccess();
            } catch (err) {
                console.log('Copy failed');
            }
            
            document.body.removeChild(textArea);
        }

        function showCopySuccess() {
            const urlDisplay = document.querySelector('.url-display');
            const originalContent = urlDisplay.innerHTML;
            
            urlDisplay.innerHTML = `
                <div style="color: #00ff7f; font-weight: bold; margin-bottom: 10px; font-size: 1.2rem;">✅ URL Copied!</div>
                <div style="color: rgba(255, 255, 255, 0.9); font-size: 0.9rem;">
                    Paste the URL in your phone's browser to access the mobile controller
                </div>
            `;
            
            setTimeout(() => {
                urlDisplay.innerHTML = originalContent;
            }, 3000);
        }

        // Keyboard controls (only for main game, not controller)
        document.addEventListener('keydown', (e) => {
            if (!isController && document.getElementById('gameSlide').classList.contains('active')) {
                switch(e.key) {
                    case 'ArrowUp':
                    case 'w':
                    case 'W':
                        e.preventDefault();
                        movePlayer(0, -1);
                        break;
                    case 'ArrowDown':
                    case 's':
                    case 'S':
                        e.preventDefault();
                        movePlayer(0, 1);
                        break;
                    case 'ArrowLeft':
                    case 'a':
                    case 'A':
                        e.preventDefault();
                        movePlayer(-1, 0);
                        break;
                    case 'ArrowRight':
                    case 'd':
                    case 'D':
                        e.preventDefault();
                        movePlayer(1, 0);
                        break;
                }
            }
        });

        // Fullscreen functionality
        function toggleFullscreen() {
            const fullscreenOverlay = document.getElementById('fullscreenOverlay');
            fullscreenOverlay.classList.add('show');
            renderFullscreenMaze();
        }

        function exitFullscreen() {
            const fullscreenOverlay = document.getElementById('fullscreenOverlay');
            fullscreenOverlay.classList.remove('show');
            fullscreenOverlay.style.display = 'none';
            
            // Re-render the main maze to ensure it's up to date
            setTimeout(() => {
                renderMaze();
                updateStatus();
            }, 100);
        }

        function renderFullscreenMaze() {
            const fullscreenMazeElement = document.getElementById('fullscreenMaze');
            
            // Calculate optimal cell size for fullscreen
            const availableWidth = window.innerWidth * 0.9;
            const availableHeight = window.innerHeight * 0.9;
            const maxCellSize = Math.min(
                Math.floor((availableWidth - 60) / MAZE_SIZE), // 60px for padding
                Math.floor((availableHeight - 60) / MAZE_SIZE)
            );
            const cellSize = Math.max(15, Math.min(maxCellSize, 40)); // Between 15px and 40px
            
            fullscreenMazeElement.style.gridTemplateColumns = `repeat(${MAZE_SIZE}, ${cellSize}px)`;
            fullscreenMazeElement.style.gridTemplateRows = `repeat(${MAZE_SIZE}, ${cellSize}px)`;
            fullscreenMazeElement.innerHTML = '';
            
            for (let y = 0; y < MAZE_SIZE; y++) {
                for (let x = 0; x < MAZE_SIZE; x++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.style.width = `${cellSize}px`;
                    cell.style.height = `${cellSize}px`;
                    cell.style.fontSize = `${Math.max(10, cellSize - 4)}px`;
                    
                    if (x === playerPos.x && y === playerPos.y) {
                        cell.className += ' player';
                        cell.textContent = playerColors[selectedPlayer - 1];
                    } else if (x === goalPos.x && y === goalPos.y) {
                        cell.className += ' goal';
                        cell.textContent = '🎯';
                    } else if (maze[y][x] === 1) {
                        cell.className += ' wall';
                    } else {
                        // Check if this is a checkpoint location
                        const checkpoint = checkpoints.find(cp => cp.x === x && cp.y === y);
                        const isCollected = collectedCheckpoints.some(cp => cp.x === x && cp.y === y);
                        
                        if (checkpoint && !isCollected) {
                            cell.className += ` checkpoint ${checkpoint.card}`;
                            cell.innerHTML = `<span style="font-size: 1.2em;">●</span>`;
                        } else {
                            cell.className += ' path';
                        }
                    }
                    
                    fullscreenMazeElement.appendChild(cell);
                }
            }
            
            // If Map 2 is selected and maze should be hidden, hide fullscreen maze too
            if (selectedMap === 'map2' && isBlinkingMode && !mazeVisible) {
                const fullscreenCells = fullscreenMazeElement.querySelectorAll('.cell');
                fullscreenCells.forEach(cell => {
                    cell.style.opacity = '0';
                });
            }
        }

        // Update the existing renderMaze function to also update fullscreen if visible
        function renderMaze() {
            if (isController) return; // Don't render maze on controller
            
            const mazeElement = document.getElementById('maze');
            const cellSize = difficulties[selectedDifficulty].cellSize;
            
            mazeElement.style.gridTemplateColumns = `repeat(${MAZE_SIZE}, ${cellSize}px)`;
            mazeElement.style.gridTemplateRows = `repeat(${MAZE_SIZE}, ${cellSize}px)`;
            mazeElement.innerHTML = '';
            
            for (let y = 0; y < MAZE_SIZE; y++) {
                for (let x = 0; x < MAZE_SIZE; x++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.style.width = `${cellSize}px`;
                    cell.style.height = `${cellSize}px`;
                    cell.style.fontSize = `${Math.max(8, cellSize - 4)}px`;
                    
                    if (x === playerPos.x && y === playerPos.y) {
                        cell.className += ' player';
                        cell.textContent = playerColors[selectedPlayer - 1];
                    } else if (x === goalPos.x && y === goalPos.y) {
                        cell.className += ' goal';
                        cell.textContent = '🎯';
                    } else if (maze[y][x] === 1) {
                        cell.className += ' wall';
                    } else {
                        // Check if this is a checkpoint location
                        const checkpoint = checkpoints.find(cp => cp.x === x && cp.y === y);
                        const isCollected = collectedCheckpoints.some(cp => cp.x === x && cp.y === y);
                        
                        if (checkpoint && !isCollected) {
                            cell.className += ` checkpoint ${checkpoint.card}`;
                            cell.innerHTML = `<span style="font-size: 1.2em;">●</span>`;
                        } else {
                            cell.className += ' path';
                        }
                    }
                    
                    mazeElement.appendChild(cell);
                }
            }
            
            // Update fullscreen maze if it's visible
            const fullscreenOverlay = document.getElementById('fullscreenOverlay');
            if (fullscreenOverlay && fullscreenOverlay.classList.contains('show')) {
                renderFullscreenMaze();
            }
            
            // If Map 2 is selected and maze should be hidden, hide it immediately after rendering
            if (selectedMap === 'map2' && isBlinkingMode && !mazeVisible) {
                hideMaze();
            }
        }

        // Close fullscreen on Escape key
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                const fullscreenOverlay = document.getElementById('fullscreenOverlay');
                if (fullscreenOverlay && fullscreenOverlay.classList.contains('show')) {
                    exitFullscreen();
                }
            }
            
            if (!isController && document.getElementById('gameSlide').classList.contains('active')) {
                switch(e.key) {
                    case 'ArrowUp':
                    case 'w':
                    case 'W':
                        e.preventDefault();
                        movePlayer(0, -1);
                        break;
                    case 'ArrowDown':
                    case 's':
                    case 'S':
                        e.preventDefault();
                        movePlayer(0, 1);
                        break;
                    case 'ArrowLeft':
                    case 'a':
                    case 'A':
                        e.preventDefault();
                        movePlayer(-1, 0);
                        break;
                    case 'ArrowRight':
                    case 'd':
                    case 'D':
                        e.preventDefault();
                        movePlayer(1, 0);
                        break;
                }
            }
        });

        // Initialize the game
        document.addEventListener('DOMContentLoaded', function() {
            if (!isController) {
                generateQR();
                loadFixedMap();
                renderMaze();
                updateStatus();
            } else {
                // Initialize controller
                loadFixedMap();
            }
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'991e0b1ca0ec1ec5',t:'MTc2MTAyMTI3Ni4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
