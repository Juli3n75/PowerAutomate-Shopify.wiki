<!-- wp:paragraph -->
<p>En suivant le lien suivant, vous pouvez télécharger mon connecteur personnalisé servant à récupérer des données (GET) depuis votre compte Shopify : <a href="https://github.com/Juli3n75/PowerAutomate" target="_blank" rel="noreferrer noopener">https://github.com/Juli3n75/PowerAutomate</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>PRÉREQUIS</strong><br>Avant de pouvoir l'utiliser, vous devez créer une Application privée dans l'administration de votre boutique Shopify. <br>Les deux informations servant à créer la connexion sont les suivantes : <br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":1889,"sizeSlug":"large","linkDestination":"none"} -->
<div class="wp-block-image"><figure class="aligncenter size-large"><img src="https://guidepowerplatform.com/wp-content/uploads/2021/07/Connector1.png" alt="" class="wp-image-1889"/></figure></div>
<!-- /wp:image -->

<!-- wp:heading -->
<h2>Téléchargemnent et déploiement</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Pour utiliser le connecteur, veuillez le télécharger de puis mon profil GitHub : <a href="https://github.com/Juli3n75/PowerAutomate-Shopify" target="_blank" rel="noreferrer noopener">https://github.com/Juli3n75/PowerAutomate-Shopify</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Télécharger le fichier nommé <a href="https://github.com/Juli3n75/PowerAutomate/blob/main/MIQUEL.JULIEN.Shopify.swagger.json" target="_blank" rel="noreferrer noopener">MIQUEL.JULIEN.Shopify.swagger.json</a> et se rendre ensuite dans l'administration de Power Automate.<br>Cliquer sur <em>Données / Connecteurs personnalisés</em> puis cliquer sur <em>Nouveau connecteur personnalisé</em> : </p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":1890,"sizeSlug":"large","linkDestination":"none"} -->
<div class="wp-block-image"><figure class="aligncenter size-large"><img src="https://guidepowerplatform.com/wp-content/uploads/2021/07/Connector2.png" alt="" class="wp-image-1890"/><figcaption>Importer le fichier</figcaption></figure></div>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Sélectionner le fichier téléchargé et donner le nom souhaité : </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":1891,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="https://guidepowerplatform.com/wp-content/uploads/2021/07/Connector3.png" alt="" class="wp-image-1891"/><figcaption>
Créer le connecteur dans votre plateforme Power Automate</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p><em>Remarque : </em>Suite au clique sur <em>Continuer</em>, il est possible que l'image du connecteur ne s'affiche pas...<br>Votre connecteur est maintenant déployé.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>Description des actions</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Dans le connecteur, il y a une liste d'actions qui sont mises à disposition pour vos flux Power Automate : </p>
<!-- /wp:paragraph -->

<!-- wp:table {"className":"is-style-stripes"} -->
<figure class="wp-block-table is-style-stripes"><table><tbody><tr><td><strong>Nom de l'action</strong></td><td><strong>Description</strong></td><td><strong>Lien Documentation API Shopify</strong></td></tr><tr><td>Retrieve all orders</td><td>Permet de récupérer toutes les commandes de votre boutique.<br>Champs obligatoires :<br> - Status : Any, closed, paid, open<br>Non obligatoires :<br> - Created_at_min : Format de la date : YYYY-MM-DD</td><td><a href="https://shopify.dev/api/admin/rest/reference/orders/order" target="_blank" rel="noreferrer noopener" title="https://shopify.dev/api/admin/rest/reference/orders/order">https://shopify.dev/api/admin/rest/reference/orders/order</a></td></tr><tr><td>Retrieve all products</td><td>Permet de récupérer tous les produits de votre boutique.<br>Champs non obligatoires :<br>- Status</td><td><a href="https://shopify.dev/api/admin/rest/reference/products" target="_blank" rel="noreferrer noopener">https://shopify.dev/api/admin/rest/reference/products</a></td></tr><tr><td>Retrieve all contact</td><td>Permet de récupérer tous les contacts de votre boutique.<br>Champs non obligatoires :<br>- State</td><td><a href="https://shopify.dev/api/admin/rest/reference/customers" target="_blank" rel="noreferrer noopener">https://shopify.dev/api/admin/rest/reference/customers</a></td></tr><tr><td>Retrieve one order</td><td>Permet de récupérer une commande spécifique de votre boutique.<br>Champs obligatoires :<br> - order_id</td><td><a href="https://shopify.dev/api/admin/rest/reference/orders/order" target="_blank" rel="noreferrer noopener">https://shopify.dev/api/admin/rest/reference/orders/order</a></td></tr><tr><td>Retrieve All Fulfillment Event</td><td>Permet de récupérer les détails de la commande, les évènements (Statut de livraison, etc.), contenant notammenent la liste des produits de la commande et les infos de livraison.<br>Champs obligatoires : <br> - order_id</td><td><a href="https://shopify.dev/api/admin/rest/reference/shipping-and-fulfillment/fulfillment" target="_blank" rel="noreferrer noopener">https://shopify.dev/api/admin/rest/reference/shipping-and-fulfillment/fulfillment</a></td></tr><tr><td>Retrieve fulfillment for an order</td><td>Permet de récupérer les évènements d'une commande spécifique.<br>Champs obligatoires :<br> - oder_id<br> - fulfillment_id</td><td><a href="https://shopify.dev/api/admin/rest/reference/shipping-and-fulfillment/fulfillment" target="_blank" rel="noreferrer noopener">https://shopify.dev/api/admin/rest/reference/shipping-and-fulfillment/fulfillment</a></td></tr><tr><td>Retrieve Abandoned checkouts</td><td>Permet de récupérer les paniers abandonnés ou en cours.<br>Champs non obligatoires : <br> - Created_at_min</td><td><a href="https://shopify.dev/api/admin/rest/reference/orders/abandoned-checkouts" target="_blank" rel="noreferrer noopener">https://shopify.dev/api/admin/rest/reference/orders/abandoned-checkouts</a></td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:heading -->
<h2>Exemple d'utilisation</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Dans l'exemple suivant, l'action<em> Retrieve all orders</em> est utilisée.<br><em>Le contexte de l'action est le suivant</em> : Je souhaite récupérer uniquement les commandes non traitées du jour. <br>Pour se faire, ajouter l'action Retrieve all orders dans votre Flux, et paramétrer l'action de cette manière :</p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":1913,"sizeSlug":"large","linkDestination":"none"} -->
<div class="wp-block-image"><figure class="aligncenter size-large"><img src="https://guidepowerplatform.com/wp-content/uploads/2021/07/image.png" alt="" class="wp-image-1913"/><figcaption>Paramétrag de l'action</figcaption></figure></div>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Le fomat de la date du jour doit être : <em>utcNow('yyyy-MM-dd')</em>.<br>Suite à l'éxecution du flux, voici le code rréceptionné sous format JSON (Jài volontairement enlevé toutes les finormations sensibles et une grande partie des données) :</p>
<!-- /wp:paragraph -->

<!-- wp:preformatted -->
<pre class="wp-block-preformatted">[
&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;"id":&nbsp;,
&nbsp;&nbsp;&nbsp;&nbsp;"admin_graphql_api_id":&nbsp;"gid://shopify/Order/",
&nbsp;&nbsp;&nbsp;&nbsp;"app_id":&nbsp;580111,
&nbsp;&nbsp;&nbsp;&nbsp;"browser_ip":&nbsp;"38.133.",
&nbsp;&nbsp;&nbsp;&nbsp;"buyer_accepts_marketing":&nbsp;false,
&nbsp;&nbsp;&nbsp;&nbsp;"cart_token":&nbsp;"89b3edb2f899d4e4eadcff932e9f47b8",
&nbsp;&nbsp;&nbsp;&nbsp;"checkout_id":&nbsp;21089527136420,
&nbsp;&nbsp;&nbsp;&nbsp;"checkout_token":&nbsp;"5f8aa8a0c6618693d81e61b9cb33afa5",
&nbsp;&nbsp;&nbsp;&nbsp;"client_details":&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"accept_language":&nbsp;"en-US,en;q=0.9",
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"browser_height":&nbsp;657,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"browser_ip":&nbsp;"38.133.",
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"browser_width":&nbsp;1349,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"session_hash":&nbsp;null,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"user_agent":&nbsp;"Mozilla/5.0&nbsp;(Windows&nbsp;NT&nbsp;10.0;&nbsp;Win64;&nbsp;x64)&nbsp;AppleWebKit/537.36&nbsp;(KHTML,&nbsp;like&nbsp;Gecko)&nbsp;Chrome/91.0.4472.124&nbsp;Safari/537.36"
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;"confirmed":&nbsp;true,
&nbsp;&nbsp;&nbsp;&nbsp;"contact_email":&nbsp;"",
&nbsp;&nbsp;&nbsp;&nbsp;<strong>"created_at":&nbsp;"2021-07-13T09:21:20-04:00",</strong>
&nbsp;&nbsp;&nbsp;&nbsp;"currency":&nbsp;"CAD",
&nbsp;&nbsp;&nbsp;&nbsp;"current_subtotal_price":&nbsp;"49.99",
&nbsp;&nbsp;&nbsp;&nbsp;
[...................................]</pre>
<!-- /wp:preformatted -->

<!-- wp:paragraph -->
<p>Dans l'ensemble des données, une unique commandée ouverte créée ce jour est récupérée. (Voir valeur en gras - Flux executé le 13 juillet 2021)</p>
<!-- /wp:paragraph -->