# プロジェクト作成
- VisualStudio2015を起動
- C#の新しいプロジェクトで、day0617を作成
- タイマーを１つ置いて、有効にする

# 完成させるもの
## ラベルを表示する
- [x] ラベルを入れておく配列 labels を定義(数は4つ以上なら任意)
- [x] コンストラクタでラベルを生成
  - [x] 必要な回数のfor文のループ
  - [x] ラベルの作成
  - [x] ラベルをコントロールに追加

## 乱数の利用
- [x] 乱数用の変数randを定義
- [x] 速度用の配列vx、vyを定義
- [x] コンストラクタ内で、速度に乱数を設定
  - vxとvyに任意の範囲の乱数を代入

## ラベルを動かす
- [x] タイマーの処理内で、ラベルに速度を足して動かす
  - for文でループを作る
  - vxとvyをラベルの座標に足す
- [x] ラベルを画面の左で跳ね返らせる
- [x] ラベルを画面の右で跳ね返らせる
  - 画面の右端はClientSize.Width
- [x] ラベルを画面の上下で跳ね返らせる
  - 画面の下端はClientSize.Height

## 初期座標を乱数にする
- [x] コンストラクタ内で、ラベルの初期座標を乱数で決める
  - [x] ラベルの幅は labels[i].Width
    - 範囲は、0 ～ 画面の幅-ラベルの幅
    - 画面の幅：ClientSize.Width
    - ラベルの幅：labels[i].Width
  - [x] ラベルの高さは labels[i].Height

## マウスが重なったら、ラベルを消す
- [x] マウスの座標をcposに求める
- [x] ラベルと重なったら消えるようにする


```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace day0617
{
    public partial class Form1 : Form
    {
        int[] vx = new int[6];
        int[] vy = new int[6];
        Label[] labels = new Label[6];
        static Random rand = new Random();
        public Form1()
        {
       
            InitializeComponent();
            for (int i = 0; i < 6; i++)
                {
                labels[i] = new Label();
                labels[i].AutoSize = true;
                labels[i].Left = rand.Next(0, ClientSize.Width-labels[i].Width);                
                labels[i].Top = rand.Next(0, ClientSize.Height - labels[i].Height);
                labels[i].Text = "★";
                Controls.Add(labels[i]);

                vx[i] = rand.Next(-10, 11);
                vy[i] = rand.Next(-10, 11);
            }
        }

        private void timer1_Tick(object sender, EventArgs e)
        {
            Point cpos;
            cpos = PointToClient(MousePosition);
            Text = "" + cpos.X + "," + cpos.Y;

            for (int i = 0; i < 6; i++)
            { 
                labels[i].Left = labels[i].Left + vx[i];
                labels[i].Top = labels[i].Top + vy[i];
                 if (labels[i].Left <= 0)
                {
                    vx[i] = vx[i] * -1;
                    
                }
                else if(labels[i].Right > ClientSize.Width)
                {
                vx[i] = -Math.Abs(vx[i]);
                }
                if (labels[i].Top <= 0)
                {
                    vy[i] = vy[i] * -1;

                }
                else if (labels[i].Bottom > ClientSize.Height)
                {
                    vy[i] = -Math.Abs(vy[i]);
                }

                if (    (labels[i].Left < cpos.X)
                    &&  (labels[i].Right > cpos.X)
                    &&  (labels[i].Top < cpos.Y)
                    &&  (labels[i].Bottom > cpos.Y))
                {
                    labels[i].Visible = false;
                }
            }
        }
    }
}

```
