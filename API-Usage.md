Ce service backend met à disposition des routes, vous trouverez ci dessous une description pour chacune d'entre elles, mais avant cela des détails généraux :

## General informations
 - L'API répondra toujours au format JSON, sauf dans le cas d'un code de réponse 500 au quel cas le format de réponse ne pourras être garanti
 - Les images en base64 sont des images en base 64 , png , RGB sans alpha , utf-8 en 256*256 mais à l'envoi une tolérance de 5 pixel de largeur et hauteur sont géré de plus si un canal alpha est envoyé il sera correctement ignoré.

## Endpoints list and details
<table>
	<thead>
		<tr>
			<th> Chemin </th>
			<th> Méthode </th>
			<th> Description </th>
			<th> Paramètres URL </th>
			<th> Corps de requête </th>
			<th> Code de réponse HTTP </th>
			<th> Response fields </th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="2"> /statistics </td>
			<td rowspan="2"> GET </td>
			<td rowspan="2"> Statistics of the application </td>
			<td rowspan="2"> ∅ </td>
			<td rowspan="2"> ∅ </td>
			<td > 200 : Ok </td>
			<td> 
				Single object with :
				<ul>
					<li> pictureCount : int</li>
					<li> contributionCount : int </li>
					<li> downloadCount : string </li>
					<li> speciesCount : int </li>
					<li> plantsCount : int </li>
				</ul>
			</td>
		</tr>
		<tr>
			<td> 500 : Internal server error </td>
			<td> ∅ </td>
		</tr>
		<!-- - -->
		<tr>
			<td rowspan="4"> /map </td>
			<td rowspan="4"> GET </td>
			<td rowspan="4"> Returns  a list of point corresponding to scanned plants </td>
			<td rowspan="4"> 
				<ul>
					<li> <b>*</b> lat : float </li>
					<li> <b>*</b> long : float </li>
					<li> <b>*</b> dlat : float </li>
					<li> <b>*</b> dlong : float </li>
					<li> species : int </li>
					<li> year : int </li>
				</ul>
			</td>
			<td rowspan="4"> ∅ </td>
			<td > 200 : Ok </td>
			<td> 
				Single object with :
				<ul>
					<li> inputs : Array of :
					<ul>
						<li> latitude : float </li>
						<li> longitude : float </li>
						<li> iaGuessedSpeciesId : int </li>
					</ul>
				</li>
			</td>
		</tr>
		<tr>
			<td> 500 : Internal server error </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 400 : Invalid request </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 416 : Too wide area `dlat*dlong > 6` </td>
			<td> ∅ </td>
		</tr>
		<!-- - -->
		<tr>
			<td rowspan="4"> /species/wiki </td>
			<td rowspan="4"> GET </td>
			<td rowspan="4"> Returns information about the given species id  </td>
			<td rowspan="4"> 
				<ul>
					<li> <b>*</b> nominalNumber : int </li>
				</ul>
			</td>
			<td rowspan="4"> ∅ </td>
			<td > 200 : Ok </td>
			<td> 
				Single object with :
				<ul>
					<li> name : string </li>
					<li> scientificName : string </li>
					<li> stats.water : int </li>
					<li> stats.light : int </li>
					<li> stats.toxicity : int </li>
					<li> refImage : string <i>256*256 Base64 image</i> </li>
					<li> desc : string </li>
				</ul>
			</td>
		</tr>
		<tr>
			<td> 500 : Internal server error </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 400 : Invalid request </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 404 : No matching species </td>
			<td> ∅ </td>
		</tr>
		<!-- - -->
		<tr>
			<td rowspan="4"> /species/list </td>
			<td rowspan="4"> GET </td>
			<td rowspan="4"> List the current species listed in the database </td>
			<td rowspan="4"> 
				<ul>
					<li> page : float <i>default : 0</i> </li>
				</ul>
			</td>
			<td rowspan="4"> ∅ </td>
			<td > 200 : Ok </td>
			<td> 
				Single object with :
				<ul>
					<li> species : Array <i> max length 25 </i> of :
					<ul>
						<li> nominalNumber : int </li>
						<li> name : string </li>
						<li> image : string <i>256*256 Base64 image</i> </li>
					</ul>
				</li>
			</td>
		</tr>
		<tr>
			<td> 400 : Invalid request </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 404 : No more pages </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 500 : Internal server error </td>
			<td> ∅ </td>
		</tr>
		<!-- - -->
		<tr>
			<td rowspan="3"> /query </td>
			<td rowspan="3"> POST </td>
			<td rowspan="3"> Adds the given entry to the database </td>
			<td rowspan="3"> 
				<ul>
					<li> <b>*</b> lat : float </li>
					<li> <b>*</b> long : float </li>
				</ul>
			</td>
			<td rowspan="3"> 
				Parsed as json in the request body : 
				<ul>
					<li> <b>*</b> image64 : string <i>256*256 Base64 image</i> </li>
				</ul>
			</td>
			<td > 201 : Ok </td>
			<td> 
				Single object with :
				<ul>
					<li> prediction : int </li>
				</ul>
			</td>
		</tr>
		<tr>
			<td> 400 : Invalid request </td>
			<td> ∅ </td>
		</tr>
		<tr>
			<td> 500 : Internal server error </td>
			<td> ∅ </td>
		</tr>
	</tbody>
</table>