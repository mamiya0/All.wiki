`<?php
$aryProfile = array(
	array(
		'id' => 1,
		'name' => '田中太郎',
		'age' => '10',
	),
	array(
		'id' => 2,
		'name' => '鈴木次郎',
		'age' => '15',
	),
	array(
		'id' => 3,
		'name' => '山田花子',
		'age' => '20',
	),
);

$startTs = microtime(TRUE);
$aryAddColumn = array('country', 'sex', 'blood_type');
addColumn($aryProfile, $aryAddColumn);
echo (microtime(TRUE) - $startTs) . ' sec.';

/**
 * 2次元配列にカラム(連想配列のキー)を追加する
 *
 * @param array			$arydata 対象の2次元配列
 * @param array/string	$varColumn 追加するカラム文字列・配列
 * @param variant		$varvalue 追加するカラムに設定する値
 * @return boolean 		指定されたカラム名がすべて追加されたか
 */
function addColumn(&$arydata, $varcolumn, $varvalue = NULL)
{
	// 指定されたカラム名がすべて追加されたかフラグ
	$blnIsAdd = TRUE;
	// 配列でないものは配列に変換
	if (! is_array($varcolumn)) {
		$varcolumn = (array)$varcolumn;
	}

	// 対象配列でループ
	foreach ((array)$arydata as $strKey => $varTmp) {
		// 追加カラム数でループ
		foreach ((array)$varcolumn as $strColumn) {
			// カラムが存在しない場合
			if (! array_key_exists($strColumn, $varTmp)) {
				$arydata[$strKey][$strColumn] = $varvalue;
			}
			// カラムが存在する場合
			else {
				$blnIsAdd = FALSE;
			}
		}
	}
	return $blnIsAdd;
}

echo '<pre style="font-size:12px">';
var_dump($aryProfile);
echo '</pre>';`