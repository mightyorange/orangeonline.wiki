	function handleFilterClick() {
		{
			let flag = true;
			let filter = ['1', '2', '3', '4'];
			let txt = '';
			for (let i = 0; i < filter.length; ++i) {
					txt = txt + "&metadata.substage=" + filter[i]
			}
			if (flag) { txt='?department=' + 'easy' + txt } else {txt='?' + txt};
			if (filter.length == 0) { txt = '' };
			console.log(txt);
		}
	}

	handleFilterClick()